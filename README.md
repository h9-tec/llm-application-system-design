# LLM Application System Design

> An engineering field guide to building reliable AI applications: distributed systems, inference, context, model gateways, tool execution, workflows, agents, evaluation, and production operations.

<p align="center">
  <img src="assets/fig-01-system-map.png" alt="Reference architecture colored by the four responsibilities: control, intelligence, truth, and measurement" width="900">
</p>

<p align="center"><em>Figure 1. The reference architecture used throughout this guide. Section 1.2 defines the four responsibilities and section 4 specifies each component.</em></p>

## About this guide

This guide is intended for software engineers, AI engineers, technical leads, architects, and candidates preparing for AI system design interviews. It focuses on application architecture rather than model training or a particular orchestration framework.

**Core principle:** treat the language model as a probabilistic component inside an otherwise controlled distributed system. Make critical decisions, permissions, side effects, and acceptance criteria explicit outside the model.

**Source and scope.** This is an independently written study guide inspired by the technical topics covered in [this two-session AI system design lecture](https://www.youtube.com/watch?v=pUsRliownT0) (approximately 4 hours 16 minutes). It is not a verbatim transcript or an official reproduction of its slides. The diagrams, code, quantitative examples, and engineering extensions below are original explanatory material. All numerical examples are hypothetical unless explicitly identified as measurements; no performance or reliability guarantees are implied. Claims that rest on published research cite their sources by author and year, listed in [section 25](#25-references); these citations were added to the guide independently and are not taken from the lecture.

### What you will be able to do

After working through the guide you should be able to:

- Explain how token-by-token inference shapes latency, cost, and capacity, and estimate each from first principles.
- Draw a reference architecture for an LLM application and state the contract and failure behavior of every component.
- Decide where a model call, a workflow, a planner, or an agent is the appropriate design, and defend the choice with measurements.
- Design tool execution so that side effects are authorized, idempotent, and auditable.
- Build an evaluation plan that reports uncertainty and can gate a release.
- Structure a system design interview answer from requirements to trade-offs.

### How to read it

| If your goal is | Read | Then |
| --- | --- | --- |
| Interview preparation | Sections 1 to 4, 14, 19, and 22 | Practice problems in 22.4 |
| Shipping a first production feature | Sections 4 to 13 | Checklist in 23 |
| Deciding whether you need an agent | Sections 14 to 19 | Case studies in 20 and 21 |
| Capacity and cost planning | Sections 2, 3, 9, and 12 | Worksheet in 22.3 |
| Evaluation and release gates | Section 13, then 19.4 | Sample-size guidance in 13.7 |

Sections 1 to 21 each end with key takeaways. The sections build on each other, but each can be read alone if you follow the cross-references.

### Conventions

Every claim in the guide is one of four kinds, and the text signals which:

| Kind of claim | How it is marked | How far to trust it |
| --- | --- | --- |
| Derivation | A formula with its assumptions stated | Exact under the assumptions; check that they hold for your system |
| Published evidence | An author-year citation linking to [section 25](#25-references) | As strong as the cited study; read it before relying on it for a decision |
| Engineering practice | Stated as guidance, without a citation | Common convention; validate it against your own workload |
| Illustrative example | Labeled hypothetical or illustrative | The arithmetic is correct; the input numbers are invented |

No numerical example in this guide is a benchmark result. The figures are original and are computed from the formulas and hypothetical examples in the text;

Notation used across sections:

| Symbol | Meaning |
| --- | --- |
| $N_{in}$, $N_{out}$, $N_{reason}$ | Input, visible output, and reasoning tokens for one model call |
| $p_{in}$, $p_{out}$ | Price per million input and output tokens |
| TTFT, TPOT | Time to first token; time per output token |
| $\lambda$ | Request arrival rate |
| $W$, $W_q$ | Mean time in system; mean time waiting in queue |
| $L$ | Mean number of requests in flight |
| $\tau$, $\rho$ | Mean service time; utilization |
| $c_a$, $c_s$ | Coefficients of variation of interarrival and service times |
| $n$, $\widehat{p}$ | Number of evaluation cases; observed success rate |
| $b$, $c$ | Discordant case counts in a paired comparison |
| $K$, $N_0$, $\Delta$ | Agent model calls; initial context size; tokens added per iteration |

## Contents

**Part I. Foundations**

1. [The mental model](#1-the-mental-model)
2. [How inference changes architecture](#2-how-inference-changes-architecture)
3. [Latency, capacity, and cost](#3-latency-capacity-and-cost)

**Part II. The request path**

4. [A production reference architecture](#4-a-production-reference-architecture)
5. [Ingress, identity, and input controls](#5-ingress-identity-and-input-controls)
6. [Intent routing and orchestration](#6-intent-routing-and-orchestration)
7. [State and context engineering](#7-state-and-context-engineering)
8. [Retrieval and grounding](#8-retrieval-and-grounding)
9. [Model gateway, routing, and caching](#9-model-gateway-routing-and-caching)
10. [Tool runtime and side effects](#10-tool-runtime-and-side-effects)
11. [Response validation and streaming](#11-response-validation-and-streaming)

**Part III. Operating in production**

12. [Production reliability and operations](#12-production-reliability-and-operations)
13. [Evaluation and testing](#13-evaluation-and-testing)

**Part IV. Workflows and agents**

14. [Workflows versus agents](#14-workflows-versus-agents)
15. [The architecture spectrum](#15-the-architecture-spectrum)
16. [Planner-executor systems](#16-planner-executor-systems)
17. [Bounded agents and feedback](#17-bounded-agents-and-feedback)
18. [Multi-agent systems](#18-multi-agent-systems)
19. [Choosing the right architecture](#19-choosing-the-right-architecture)

**Part V. Applied design**

20. [Case study: customer support and billing](#20-case-study-customer-support-and-billing)
21. [Case study: CI build repair](#21-case-study-ci-build-repair)
22. [System design interview playbook](#22-system-design-interview-playbook)
23. [Production readiness checklist](#23-production-readiness-checklist)

**Reference material**

24. [Glossary and further study](#24-glossary-and-further-study)
25. [References](#25-references)

---

## 1. The mental model

### 1.1 What changes when an application contains an LLM?

Conventional backend architecture is familiar: authenticate a request, load state, apply rules, access databases and services, and return a response. Introducing an LLM does not eliminate those components. It introduces an unusual kind of dependency: one whose output quality, output length, execution time, and resource use can vary even when a request appears identical.

```mermaid
flowchart LR
    U[Client] --> G[API gateway]
    G --> S[Application service]
    S --> DB[(Database)]
    S --> C[(Cache)]
    S --> Q[Queue]
    S --> D[Downstream service]
    S --> L[Language model]
    L -. Probabilistic response .-> S
```

A conventional service is not always perfectly deterministic either. Mutable data, time, concurrency, nondeterministic scheduling, external systems, and random number generators introduce variation. The distinction is that a traditional service can usually enforce an explicit contract for a given state and input. An LLM's semantic correctness cannot generally be established by checking a status code or comparing a response with a single expected string.

| Property | Conventional service | LLM-dependent component |
| --- | --- | --- |
| Output | Often specified by a contract | Sampled or decoded from a learned distribution |
| Failure | Exceptions, timeouts, explicit domain errors | Those failures plus plausible but incorrect content |
| Latency | Often predictable within a workload class | Varies with context, output length, queueing, tools, and model |
| Cost | Usually tied to requests, resources, or compute time | Often tied to tokens and inference steps; agent loops add variability |
| State | Explicitly stored and accessed by code | Supplied through context or provider-managed state |
| Validation | Schema, invariants, business rules | The same checks plus grounding and task-specific quality evaluation |
| Testing | Unit, integration, contract, load tests | Traditional tests plus representative datasets and statistical evaluation |

### 1.2 Separate four responsibilities

An LLM application needs at least four conceptual responsibilities. They need not be separate microservices.

- **Intelligence:** interpret language, generate content, classify ambiguous intent, or propose an action.
- **Control:** choose what actions are allowed, enforce policy, and terminate execution.
- **Truth:** obtain authoritative facts from databases, tools, or verified evidence.
- **Measurement:** observe actual behavior and evaluate quality, latency, safety, and cost.

```mermaid
flowchart TB
    U[User request] --> H[Application control layer]
    H --> M[Model: propose or generate]
    M --> H
    H --> P[Policy and permissions]
    H --> T[Authoritative systems]
    H --> V[Validation and evaluation]
    P --> H
    T --> H
    V --> H
    H --> R[Authorized response or action]
```

The model is valuable because it handles ambiguous language and flexible reasoning. The control layer is valuable because ambiguity must not determine whether an unauthorized operation executes.

### 1.3 Failure is more than an HTTP error

A successful HTTP response can still contain a wrong invoice total, an unsupported claim, an invented source, an incorrect tool argument, or an invalid decision. Treat transport success, syntactic validity, factual correctness, and authorization as different dimensions.

> **Design rule:** never interpret a successful model API response as proof that the application task succeeded.

> **Key takeaways**
>
> - An LLM is a probabilistic dependency: output quality, length, latency, and cost vary even for similar requests.
> - Separate intelligence, control, truth, and measurement. The model supplies the first; application code owns the other three.
> - A successful API response proves transport success only. Validity, correctness, and authorization are separate checks.

---

## 2. How inference changes architecture

### 2.1 Autoregressive generation

For an autoregressive model, a prompt becomes a sequence of token IDs. Given preceding tokens, the model produces logits over a vocabulary; a decoding strategy selects the next token. The selected token becomes part of the next step's context.

For a generated sequence $y_1,\ldots,y_n$ conditioned on input $x$:

$$
P(y_1,\ldots,y_n\mid x)=\prod_{t=1}^{n}P(y_t\mid x,y_{\lt t})
$$

```mermaid
flowchart LR
    P[Input text] --> T[Tokenizer]
    T --> F[Model forward pass]
    F --> L[Next-token logits]
    L --> D[Decoding strategy]
    D --> E{Stop condition?}
    E -->|No| A[Append selected token]
    A --> F
    A --> S[Emit token or chunk]
    E -->|Yes| R[Final response]
```

A stop condition may be an end-of-sequence token, a configured output limit, a tool-call boundary, a cancellation, or a provider-specific termination condition. Streaming lets the application display partial output while generation continues.

### 2.2 Temperature and sampling

Temperature rescales logits before normalization. For positive temperature $T$ and vocabulary size $V$:

$$
p_i=\frac{\exp(z_i/T)}{\sum_{j=1}^{V}\exp(z_j/T)}
$$

- Lower temperatures concentrate probability around higher-logit tokens.
- Higher temperatures flatten the distribution, increasing diversity.
- Top-k limits candidate tokens to the k highest-scoring options; top-p (nucleus sampling) keeps the smallest set of tokens whose cumulative probability reaches a threshold p ([Holtzman et al., 2020](#25-references)).
- Greedy decoding is commonly requested through a temperature setting of zero, though exact API semantics vary.

<p align="center">
  <img src="assets/fig-02-temperature-sampling.png" alt="Bar charts of the same six logits at temperatures 0.5, 1.0, and 2.0, with the top-p nucleus highlighted" width="820">
</p>

<p align="center"><em>Figure 2. Temperature and top-p on one example. At T = 0.5 the top token holds 78% of the probability and the nucleus has two tokens; at T = 2.0 the top token holds 34% and the nucleus has five. Illustrative logits.</em></p>

Greedy decoding is not a universal reproducibility guarantee. Model revisions, backend implementation, floating-point reductions, batching, tie-breaking, retrieval results, and tool responses can change outputs. Pin model versions where supported and record decoding parameters, but evaluate behavior rather than relying on byte-for-byte equality. One study ran five LLMs configured to be deterministic 10 times each on eight tasks: none gave repeatable accuracy across all tasks, and accuracy varied by up to 15% between runs ([Atil et al., 2025](#25-references)).

### 2.3 Prefill and decode

Inference has two useful phases for architecture reasoning.

```mermaid
flowchart LR
    I[Prompt tokens] --> P[Prefill: process input]
    P --> K[(Attention KV cache)]
    P --> F[First generated token]
    F --> D[Decode next token]
    K --> D
    D --> K
    D --> O[Stream output]
    D -->|Until stop| D
```

| Phase | Work performed | Typical optimization targets |
| --- | --- | --- |
| Prefill | Processes the input sequence and initializes cached attention state | Prompt length, prefix reuse, batching, GPU compute |
| Decode | Repeatedly produces new tokens | KV-cache capacity, memory bandwidth, scheduling, output length |

These are useful approximations; hardware, architecture, quantization, batching, and serving strategy affect which resource dominates.

### 2.4 Why the KV cache matters

In transformer inference, previously computed attention keys and values can be reused instead of recomputing the entire prefix for every generated token. For a standard decoder architecture with uniform layers, a rough cache size per sequence is:

$$
M_{KV}\approx 2L\,S\,H_{KV}\,d_h\,b
$$

Here $L$ is layer count, $S$ cached sequence length, $H_{KV}$ key/value heads, $d_h$ head dimension, and $b$ bytes per cached element. The factor of two represents keys and values. This estimate excludes allocator overhead, padding, metadata, architecture-specific optimizations, and shared prefixes. $H_{KV}$ can be smaller than the number of query heads: grouped-query attention shares each key/value head across a group of query heads, which shrinks the cache in proportion ([Ainslie et al., 2023](#25-references)).

Example: 32 layers, 8 KV heads, 128 dimensions, BF16 cache elements (2 bytes), and 4096 cached tokens require approximately 512 MiB of KV storage per sequence before overhead. Under concurrency, KV memory can become a bottleneck even when weights fit on the GPU. Forty concurrent sequences of that length need about 20 GiB. In one reported deployment of a 13B-parameter model on a 40 GB GPU, the KV cache took more than 30% of memory, and fragmentation from contiguous per-request allocation limited the batch size; paged KV-cache allocation was introduced to address this ([Kwon et al., 2023](#25-references)).

<p align="center">
  <img src="assets/fig-03-kv-cache-memory.png" alt="Line chart of KV-cache memory against cached tokens per sequence for 1, 8, 16, and 32 concurrent sequences" width="820">
</p>

<p align="center"><em>Figure 3. KV-cache memory from the formula above. Thirty-two concurrent sequences exhaust a 24 GiB budget at 6,144 cached tokens each, long before a 16,384-token window is full.</em></p>

### 2.5 A model is not its harness

The model generates token sequences. The **harness** is the software that builds requests, stores state, exposes tools, parses results, invokes authorized functions, handles errors, enforces budgets, and decides whether to continue. A provider may implement some of these responsibilities on behalf of an application, but the distinction remains.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness
    participant M as LLM
    participant T as Tool service
    U->>H: Request
    H->>M: Context and allowed tool schemas
    M-->>H: Proposed tool call
    H->>H: Validate and authorize
    H->>T: Execute authorized operation
    T-->>H: Typed result
    H->>M: Context plus tool result
    M-->>H: Final answer proposal
    H->>H: Validate result
    H-->>U: Response
```

Calling a model does not automatically create an agent. Giving a model access to a tool schema does not give it execution rights. Those are architectural decisions implemented by the harness.

> **Key takeaways**
>
> - Generation is autoregressive: one decoding step per output token, so output length drives latency.
> - Prefill and decode stress different resources. The KV cache makes decode affordable and makes memory a concurrency limit.
> - Temperature zero reduces variation but does not guarantee reproducibility. Evaluate behavior, not byte equality.
> - The harness, not the model, executes tools and enforces limits.

---

## 3. Latency, capacity, and cost

### 3.1 User-perceived latency

Useful latency metrics include:

| Metric | Meaning |
| --- | --- |
| Time to first token (TTFT) | Request arrival to the first generated token at the measurement boundary |
| Time per output token (TPOT) | Average interval between successive generated tokens after the first |
| Inter-token latency (ITL) | Observed intervals between output tokens or chunks |
| End-to-end latency | Full request arrival to final response or action completion |
| Time to first visible content | Request arrival to the first user-visible output; later than TTFT when hidden reasoning or validation buffering comes first |
| Queue time | Time waiting for an execution slot |

Be explicit about measurement boundaries. Provider TTFT may exclude your network, retrieval, authentication, and orchestration time. User-perceived first content may differ from the first token if output is buffered for validation.

For one model call, an illustrative approximation is:

$$
T_{e2e}\approx T_{ingress}+T_{retrieval}+T_{model,first}+(N_{out}-1)\,TPOT+T_{post}
$$

If $T_{model,first}$ already includes provider queueing, do not count it again. For a workflow, add sequential stages and approximate independent parallel stages by their maximum completion time, including coordination overhead.

```mermaid
flowchart LR
    A[Ingress] --> B[Retrieve evidence]
    B --> C[Provider queue]
    C --> D[Prefill]
    D --> E[First token]
    E --> F[Decode remaining tokens]
    F --> G[Validate and complete]
```

**Reasoning tokens.** Models that reason before answering generate $N_{reason}$ tokens that the user does not see as answer text. They are decoded like any other output tokens, so they delay the first visible answer token and lengthen the call:

$$
T_{first\ visible}\approx T_{ingress}+T_{retrieval}+T_{model,first}+N_{reason}\,TPOT
$$

$$
T_{e2e}\approx T_{ingress}+T_{retrieval}+T_{model,first}+(N_{reason}+N_{out}-1)\,TPOT+T_{post}
$$

Setting $N_{reason}=0$ recovers the previous formula. Check what a reported TTFT refers to: the first reasoning token, the first streamed reasoning summary, or the first answer token. $N_{reason}$ varies by request and by reasoning-effort setting, so it widens the latency distribution as well as shifting its mean. Budget it explicitly, in the same way as output length.

### 3.2 Worked latency example

Assume a service has the following hypothetical stage times:

| Stage | Time |
| --- | ---: |
| Authentication and routing | 100 ms |
| Retrieval | 180 ms |
| Queue + prefill + first token | 420 ms |
| Remaining 119 tokens at 20 ms each | 2,380 ms |
| Final validation | 70 ms |
| Total | 3,150 ms |

The first model token is available around 700 ms. Full completion is approximately 3.15 seconds. Reducing output length from 120 to 60 tokens saves about 1.2 seconds at the assumed decode rate. A shorter prompt or faster retrieval mainly improves TTFT.

Now suppose the same call first generates 300 hidden reasoning tokens at the same 20 ms per token. The first visible answer token arrives at about 6.7 seconds instead of 0.7 seconds, and completion moves from 3.15 to 9.15 seconds. Streaming does not hide this delay unless the application shows progress or a reasoning summary while the model works.

<p align="center">
  <img src="assets/fig-04-latency-timeline.png" alt="Timeline of request stages without reasoning and with 300 hidden reasoning tokens" width="820">
</p>

<p align="center"><em>Figure 4. The worked example as a timeline. Decode dominates the call without reasoning; hidden reasoning moves the first visible token from 0.70 s to 6.70 s.</em></p>

### 3.3 Token economics

For input and output prices quoted per million tokens:

$$
C_{call}=\frac{N_{in}p_{in}+N_{out}p_{out}}{10^6}
$$

Where a model produces reasoning tokens, they belong in the output term. Providers commonly count them as output tokens and bill them at the output rate ([OpenRouter, n.d.](#25-references)); confirm the rule for your provider and model:

$$
C_{call}=\frac{N_{in}p_{in}+(N_{out}+N_{reason})\,p_{out}}{10^6}
$$

A complete application must also include cached-input pricing where applicable, retrieval, tools, infrastructure, retries, monitoring, and human review:

$$
C_{request}=\sum_{i=1}^{K} C_i+C_{retrieval}+C_{tools}+C_{infra}+C_{review}
$$

Suppose an illustrative model charges USD 2 per million input tokens and USD 8 per million output tokens. A request with 3,000 input tokens and 500 output tokens costs USD 0.010 for the model call alone. At one million such requests, that is USD 10,000 before any other costs.

| Scenario | Input tokens | Output tokens | Illustrative model cost |
| --- | ---: | ---: | ---: |
| Short classification | 300 | 30 | \$0.00084 |
| Grounded answer | 3,000 | 500 | \$0.01000 |
| Grounded answer plus 500 reasoning tokens | 3,000 | 500 + 500 | \$0.01400 |
| Long analysis | 12,000 | 2,000 | \$0.04000 |
| Five calls equivalent to grounded answer | 15,000 | 2,500 | \$0.05000 |

These are arithmetic scenarios, not current vendor prices or measured agent overhead. The reasoning row costs 40% more than the plain grounded answer although the visible response has the same length. Repeated agent calls may grow in input size because previous observations are included in context.

<p align="center">
  <img src="assets/fig-05-cost-scenarios.png" alt="Stacked bars of model cost per 1,000 requests for five scenarios, split into input, output, and reasoning tokens" width="820">
</p>

<p align="center"><em>Figure 5. The scenarios from the table, per 1,000 requests. Output tokens cost four times as much per token here, so 500 reasoning tokens add as much as the whole visible answer.</em></p>

### 3.4 Capacity planning

For a stable system, Little's Law relates average in-flight work $L$, arrival rate $\lambda$, and average time in system $W$ ([Little, 1961](#25-references)):

$$
L=\lambda W
$$

At 40 requests/second and 3 seconds average completion time, the application has roughly 120 concurrent in-flight requests. At 400 generated tokens/request, the average offered decode workload is 16,000 output tokens/second, before accounting for bursts and retries.

**Size prefill and decode separately.** Section 2.3 showed that the two phases stress different resources, so a capacity plan needs both token rates. If the same requests carry 3,000 input tokens each, the offered prefill workload is 120,000 input tokens/second, 7.5 times the decode rate. Retrieval-heavy and agentic workloads are typically input-dominated (section 17.5 shows why), so sizing on output tokens alone understates the load. Prefix caching reduces prefill compute only for the cached share of the prompt. Routing changes which model serves a request, and speculative decoding changes the compute spent per output token; neither changes the offered token demand.

**Little's Law does not predict latency.** It is an identity among long-run averages. It tells you how many requests are in flight for a given $W$, but not how $W$ changes as load rises, and that dependence is nonlinear. For a single-server queue with general arrival and service distributions, Kingman's approximation for the mean time spent waiting in the queue is ([Kingman, 1961](#25-references)):

$$
W_q\approx\frac{\rho}{1-\rho}\cdot\frac{c_a^2+c_s^2}{2}\cdot\tau
$$

Here $\tau$ is the mean service time, $\rho=\lambda\tau$ is utilization, and $c_a$ and $c_s$ are the coefficients of variation (standard deviation divided by mean) of interarrival and service times. Three consequences follow directly:

- Waiting grows without bound as $\rho$ approaches 1. The last few points of utilization are the most expensive.
- Variability multiplies waiting. LLM service times vary widely because output length differs by request, so $c_s$ is rarely small.
- A longer mean service time $\tau$ scales the whole curve.

| Utilization $\rho$ | Mean queue wait $W_q$ when $c_a=c_s=1$ |
| ---: | ---: |
| 0.50 | $1.0\,\tau$ |
| 0.70 | $2.3\,\tau$ |
| 0.80 | $4.0\,\tau$ |
| 0.90 | $9.0\,\tau$ |
| 0.95 | $19.0\,\tau$ |

Moving from 70% to 90% utilization adds 29% more throughput and roughly quadruples the mean wait. Real LLM serving is not a single first-come-first-served server: engines batch requests continuously, per-token speed degrades as the batch grows, and several replicas serve in parallel. Multi-server systems wait less at the same utilization, but the same knee appears as $\rho$ approaches 1. Treat the formula as an explanation of the shape, then measure the actual latency-versus-load curve and choose a target utilization that leaves headroom for bursts.

<p align="center">
  <img src="assets/fig-06-queue-wait-vs-utilization.png" alt="Curves of mean queue wait against utilization for three levels of variability" width="820">
</p>

<p align="center"><em>Figure 6. Kingman's approximation. The dots mark the table values at 70% and 90% utilization. Higher variability moves the knee to the left.</em></p>

**Plan for the tail, not the mean.** Users experience p95 and p99, and multi-step requests amplify tail events. If a request needs $n$ calls and each independently exceeds its latency threshold with probability $p$, the probability that at least one is slow is $1-(1-p)^n$. With $p=0.01$ this is 4.9% for 5 calls, 9.6% for 10 calls, and 63% for 100 calls ([Dean and Barroso, 2013](#25-references)). A workflow or agent that makes many model and tool calls therefore has at least one call slower than its per-call p99 far more often than 1% of the time.

<p align="center">
  <img src="assets/fig-07-tail-amplification.png" alt="Probability that at least one of n calls is slow, for per-call probabilities of 0.1%, 1%, and 5%" width="820">
</p>

<p align="center"><em>Figure 7. Tail amplification under independence. Correlated slowness, such as a shared overloaded dependency, changes the numbers but not the direction.</em></p>

Self-hosted capacity planning needs measured throughput under representative prompt lengths, output lengths, concurrency, and latency objectives. Hosted systems need request/token quotas, quota headroom, and provider-dependent capacity limits. Neither requests/second alone nor peak benchmark tokens/second is sufficient.

### 3.5 Bound every expensive path

A production request should carry a deadline, a maximum output length, cumulative token/cost limits, and tool/iteration limits. Reserve capacity before starting expensive work; reconcile estimated and actual usage afterward. Treat per-user quotas and per-request budgets as separate protections.

```mermaid
flowchart TD
    R[Request] --> Q{Tenant quota available?}
    Q -->|No| X[Rate limit or reject]
    Q -->|Yes| B[Reserve request budget]
    B --> M[Execute bounded work]
    M --> C{Budget and deadline remain?}
    C -->|Yes| N{More work required?}
    N -->|Yes| M
    N -->|No| V[Validate completion]
    C -->|No| F[Stop safely and report incomplete]
    V --> U[Reconcile actual usage]
    F --> U
```

### 3.6 Common estimation mistakes

| Mistake | Why it is wrong | Do instead |
| --- | --- | --- |
| Quoting requests per second without token counts | Two workloads with the same request rate can differ tenfold in token load | State input and output tokens per request and derive both token rates |
| Using a benchmark's peak tokens per second as capacity | Peak throughput is reached at batch sizes where per-request latency is worst | Measure throughput at the concurrency that still meets the latency objective |
| Planning to the mean | Queueing and fan-out make the tail the user experience | Set objectives at p95 or p99 and size for a target utilization |
| Ignoring hidden output | Reasoning tokens and retries are billed and take time | Include them in the output count and in the latency model |
| Treating cache hits as guaranteed | Prefix caches depend on exact prefix matches and on retention windows | Measure the hit rate and budget for the miss case |
| Multiplying single-call cost by step count for agents | Context grows with each step, so later calls cost more | Use the growth model in section 17.5 |

> **Key takeaways**
>
> - Measure TTFT and TPOT at a stated boundary. Reasoning tokens delay the first visible answer and are billed as output.
> - Size prefill and decode token rates separately, and plan for utilization and tail latency, not only for means.
> - Cost per accepted task, including retries and escalation, matters more than cost per call.
> - Bound every expensive path with deadlines and budgets enforced in code.

---

## 4. A production reference architecture

This is a component map, not a mandate to deploy every box as a microservice. Begin with logical modules in one service when the workload and team permit it. Split them only when ownership, scaling, reliability, compliance, or isolation justifies the complexity.

```mermaid
flowchart TB
    U[Client] --> A[API gateway and authentication]
    A --> I[Input controls and quotas]
    I --> R[Intent router]
    R --> O[Orchestrator or workflow runtime]
    O --> C[Context builder]
    C --> S[(Conversation and task state)]
    C --> K[Retrieval service]
    K --> VDB[(Search and vector indexes)]
    C --> G[Model gateway]
    G --> L[Model providers or self-hosted inference]
    L --> G
    G --> O
    O --> T[Tool runtime and authorization]
    T --> B[Business services and databases]
    B --> T
    T --> O
    O --> H[Human approval service]
    H --> O
    O --> V[Output validation]
    V --> P[Response assembly and streaming]
    P --> U
    A -.-> X[Telemetry, evaluations and budgets]
    O -.-> X
    G -.-> X
    T -.-> X
    V -.-> X
```

### 4.1 Component contracts

| Component | Input | Output | Why it exists |
| --- | --- | --- | --- |
| API gateway | Request and credential | Authenticated request envelope | Identity, transport, admission control |
| Input controls | Request envelope | Accepted, rejected, or sanitized request | Size, abuse, domain, risk, quota controls |
| Router | Intent and request metadata | Allowed execution path | Prevent unnecessary model use and select suitable handling |
| Orchestrator | Task and state | Ordered execution and final candidate | Manage dependencies, state transitions, deadlines |
| Context builder | User input, history, evidence, policies | Token-bounded model input | Supply information that the model lacks |
| Retrieval | Query and access scope | Relevant authorized evidence | Ground answers in external knowledge |
| Model gateway | Model request and budget | Normalized model result | Routing, provider differences, token accounting, fallback |
| Tool runtime | Proposed call and identity | Typed result or typed failure | Enforce permissions and execute real operations |
| Approval service | Pending sensitive action | Approved, denied, or expired decision | Human control and auditability |
| Output validator | Candidate result and evidence | Accepted, repaired, abstained, or escalated result | Enforce acceptance criteria |
| Response layer | Accepted result | User-visible response | Format, cite, stream, and communicate failures |
| Observability | Events and execution spans | Metrics, traces, eval inputs | Debugging, quality monitoring, cost allocation |

### 4.2 What can be omitted?

| Application | Minimal design | Additional components as justified |
| --- | --- | --- |
| Short text classification | Gateway, model call, schema validation | Routing, batch execution, evaluation |
| Internal documentation assistant | Identity, retrieval, context, model, citations | Query rewriting, reranking, document-level permissions |
| Customer support with refunds | State, workflow, tools, authorization, validation | Approval queue, durable execution, audit and idempotency |
| Coding repair agent | Sandbox, tool runtime, bounded loop, verifier | Checkpointing, artifact store, approval before merge |

Every component has a maintenance cost. A diagram becomes a design only when each component has a reason, a contract, and a failure behavior.

> **Key takeaways**
>
> - The architecture is a map of responsibilities, not a deployment diagram. Start with modules in one service.
> - Each component earns its place with a purpose, a contract, and a defined failure behavior.
> - Omit what the application does not need, and record why.

---

## 5. Ingress, identity, and input controls

### 5.1 Identity propagation

An assistant can act on behalf of a user, but the model is not the source of that user's identity. Authenticate at ingress, derive tenant and principal identifiers server-side, and propagate a trusted authorization context to downstream services. Never accept a user ID from model output as proof of authorization.

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gateway
    participant O as Orchestrator
    participant T as Tool runtime
    participant S as Billing service
    U->>G: Credential and request
    G->>G: Verify credential and tenant
    G->>O: Trusted principal and request ID
    O->>T: Proposed invoice lookup plus principal
    T->>S: Scoped service request
    S->>S: Verify object ownership
    S-->>T: Authorized invoice or denial
    T-->>O: Typed result
```

### 5.2 Admission control and input policy

Inputs may contain excessive text, malicious instructions, unexpected files, confidential data, or requests outside the application's domain. Enforce payload size, token limits, file type and size restrictions, and quotas before performing expensive work. Risk classification can help choose processing paths, but it should not replace authorization.

A public application might accept general language but have a narrow tool scope. An internal assistant might access sensitive documents but require strong tenant isolation. A finance assistant might allow reading statements but require explicit authorization and approval for money movement.

### 5.3 Prompt injection and untrusted data

A model may interpret retrieved documents, webpage content, tool results, and user text as instructions. When an adversary plants such instructions in data the application is likely to retrieve, without any direct access to the application itself, the attack is called indirect prompt injection ([Greshake et al., 2023](#25-references)). Prompt formatting and delimiters help communicate intended roles but do not establish a security boundary. Enforce authorization in code, minimize tool privileges, label data provenance, filter sensitive outputs, and keep external content from directly controlling execution.

```mermaid
flowchart TD
    D[Untrusted user or retrieved text] --> C[Context builder with provenance]
    C --> M[LLM proposes action]
    M --> P{Deterministic policy check}
    P -->|Allowed| T[Scoped tool execution]
    P -->|Denied| R[Safe refusal or escalation]
    T --> A[Audit record]
```

Security also includes encryption, access logging, retention controls, secret management, cross-tenant isolation, and a documented threat model. Treat these as normal application architecture, not optional prompt engineering.

### 5.4 Data exfiltration paths

Authorization answers one question: may this principal perform this action on this object? It does not answer a second one: can data that this principal is allowed to read leave the system through a channel an attacker controls? Indirect prompt injection makes the second question practical. Planted instructions can tell the model to encode private context into an output that reaches the attacker, and the model needs no forbidden permission to do it ([Greshake et al., 2023](#25-references)).

The exposure is greatest when a single model context combines three capabilities ([Willison, 2025](#25-references)):

1. Access to private data.
2. Exposure to untrusted content.
3. A way to send data out.

Each capability is useful alone. Together they give injected text something to steal and a route to deliver it. Design every execution path so that at least one of the three is absent or tightly controlled.

<p align="center">
  <img src="assets/fig-08-exfiltration-trifecta.png" alt="Venn diagram of access to private data, exposure to untrusted content, and a way to send data out" width="760">
</p>

<p align="center"><em>Figure 8. The three capabilities whose combination enables data theft through prompt injection (after Willison, 2025).</em></p>

| Outbound channel | How data leaves | Control |
| --- | --- | --- |
| Rendered links and images | The model emits a URL with private data in the path or query string; the client fetches an image automatically, or the user clicks a link | Render only allowlisted domains; do not auto-fetch model-generated URLs; proxy or strip external images |
| Outbound tools such as HTTP fetch, email, and webhooks | Private data is placed in tool arguments addressed to an external destination | Egress allowlists, argument-level policy, approval for new external recipients |
| Writes to shared or public resources | Data is written where a wider audience can read it, such as a public repository or shared document | Scope write permissions; classify destinations by audience |
| Logs, traces, and caches | Sensitive context is copied into lower-trust stores or reused across tenants | Redaction, access control, tenant-scoped cache keys (sections 9.2 and 12.3) |

```mermaid
flowchart LR
    P[Private data in context] --> M[LLM]
    U[Untrusted content in context] --> M
    M --> O[Proposed output or tool call]
    O --> E{Destination allowlisted and data flow permitted?}
    E -->|Yes| X[Release or execute]
    E -->|No| B[Block, redact, or require approval]
    B --> A[Audit record]
```

Enforce these controls in code at the release and tool boundaries, not through instructions to the model. A stronger pattern separates the two roles entirely: a privileged model plans from the trusted request and never reads untrusted data, a quarantined model processes untrusted data and has no tools, and the runtime tracks where each value came from so that policy is checked on data flows when a tool is called ([Debenedetti et al., 2025](#25-references)). Output classifiers and injection detectors reduce risk, but they are probabilistic and should not be the only barrier in front of sensitive data.

> **Key takeaways**
>
> - Identity is established at ingress and propagated by infrastructure. It never comes from model output.
> - Delimiters and prompt wording are not security boundaries. Enforce authorization in code and keep tool privileges minimal.
> - Treat data exfiltration as its own threat: control at least one of private data, untrusted content, and outbound channels on every path.

---

## 6. Intent routing and orchestration

Routing answers a question before spending resources: what kind of task is this, and which path should handle it?

```mermaid
flowchart TD
    U[User request] --> R{Intent and risk classification}
    R -->|Known FAQ| F[Approved FAQ or search]
    R -->|Account lookup| A[Read-only workflow]
    R -->|Billing dispute| B[Billing workflow]
    R -->|Ambiguous| C[Ask for necessary detail]
    R -->|High risk or out of scope| H[Escalate or decline]
```

A router may use rules, a trained classifier, embeddings, an LLM with structured output, or a combination. Use cheap, deterministic checks where they work. Measure routing confusion matrices and downstream error costs rather than optimizing only aggregate intent accuracy.

For example, an incorrect FAQ route is inconvenient; an incorrect route into an irreversible action path can be much more serious. A confidence score generated by a model is not automatically calibrated. Modern neural networks are often miscalibrated, and calibration has to be measured, for example with reliability diagrams and expected calibration error ([Guo et al., 2017](#25-references)). If a threshold controls escalation, calibrate it on representative labeled data and measure coverage versus error.

### 6.1 Orchestration is not a synonym for agency

The orchestrator manages what happens next. In a workflow, transitions are implemented by application code. In an agent, a model can choose the next action within a defined environment. Both can call models and tools, maintain state, stream progress, and operate asynchronously.

Persist enough execution state for resuming an interrupted task. A robust state machine distinguishes a step that has not started from one that is running, succeeded, failed, or has an uncertain external outcome.

> **Key takeaways**
>
> - Route before spending: cheap deterministic checks first, model-based classification where language is ambiguous.
> - Judge a router by the cost of its errors per route, not by aggregate accuracy, and calibrate any confidence threshold on labeled data.
> - Orchestration manages what happens next. It becomes agency only when the model chooses the next step.

---

## 7. State and context engineering

### 7.1 State is not the context window

A model API may provide conversation identifiers or managed state, but the application still needs an explicit understanding of what state is authoritative, who owns it, and how it is updated.

| State type | Example | Appropriate storage |
| --- | --- | --- |
| Conversation | Recent messages and summaries | Durable conversation store |
| Task | Current step, status, attempts, tool results | Workflow database or event log |
| Business | Invoices, orders, permissions | Authoritative business systems |
| User preferences | Language or response format | Scoped profile store |
| Model input | Instructions, selected history, evidence | Per-call constructed context |
| Runtime budget | Deadline, tokens, tool-call counters | Request/task execution state |

```mermaid
flowchart LR
    U[Current request] --> B[Context builder]
    H[(Conversation history)] --> B
    S[(Task state)] --> B
    P[System policy and tool schemas] --> B
    E[Authorized retrieved evidence] --> B
    B --> F[Token budget and selection]
    F --> M[Model input]
```

### 7.2 Budget the context window

For a total context capacity $C$, a conservative input budget is:

$$
N_{system}+N_{tools}+N_{history}+N_{retrieval}+N_{request}+N_{reserved\ output}\leq C
$$

Model-specific limits can include separate input/output restrictions, hidden reasoning tokens, or provider overhead. Use the provider's actual tokenizer and documented limits. Reserve space for output instead of filling every available input token.

| Segment | Example allocation for a 16,384-token total limit |
| --- | ---: |
| System instructions | 800 |
| Tool schemas | 1,500 |
| Conversation history and summary | 2,500 |
| Retrieved evidence | 6,000 |
| Current request and metadata | 500 |
| Reserved output | 2,500 |
| Safety headroom | 2,584 |
| Total | 16,384 |

The numbers illustrate budgeting, not a universal configuration.

### 7.3 Context quality beats context volume

Longer context can increase cost and latency, and can make relevant information harder to locate. In controlled multi-document question answering and key-value retrieval tests, accuracy was highest when the relevant information sat at the beginning or end of the context and dropped when it sat in the middle, including for long-context models ([Liu et al., 2024](#25-references)). Even if a model accepts a very large window, retrieval and selection remain valuable. Build context around the task: what must be known, what is optional, and what should not be exposed at all?

Use bounded recent history, typed task facts, source-grounded summaries, document retrieval, and explicit expiration for stale observations. Preserve authoritative identifiers and exact amounts outside free-text summaries. A summary can compress a conversation; it must not become the system of record for financial state or permission decisions.

### 7.4 Example request envelope

```json
{
  "request_id": "req_001",
  "tenant_id": "tenant_a",
  "principal_id": "user_42",
  "conversation_id": "conv_17",
  "task_id": "task_12",
  "intent": "billing_dispute",
  "deadline_ms": 8000,
  "max_model_calls": 3,
  "max_tool_calls": 5,
  "max_output_tokens": 500,
  "policy_version": "billing-v1"
}
```

The trusted identifiers and limits are populated by application infrastructure. The model receives only fields needed for its task.

### 7.5 Managing context over long tasks

Long conversations and agent runs outgrow any window. Four techniques manage that, and each has a characteristic failure mode:

| Technique | What it does | Failure mode | Safeguard |
| --- | --- | --- | --- |
| Sliding window | Keeps the most recent turns verbatim | Early constraints and decisions fall out of view | Pin task facts and constraints outside the window |
| Summarization (compaction) | Replaces older turns with a model-written summary | Summaries drop or distort details, and errors compound when summaries are summarized again | Keep exact values in typed state; summarize from the source, not from earlier summaries |
| Retrieval memory | Stores past content externally and retrieves what is relevant | Relevant items are missed, or stale items are returned | Scope by user and task; attach timestamps and expiry |
| Artifact references | Stores large tool outputs outside the context and passes a handle | The model cannot reason over content it cannot see | Provide a tool that reads a specific slice on demand |

A practical ordering: typed task state first, because it is exact; artifact references for large outputs; retrieval for long-tail history; summarization last, because it is lossy. Whatever the mix, evaluate task success with and without each technique. Compaction that saves tokens can cost accuracy, and only measurement shows which effect is larger for a given task.

> **Key takeaways**
>
> - The context window is a per-call input, not the system's state. Authoritative state lives in stores that code controls.
> - Budget the window explicitly and reserve room for output.
> - Select context for the task. More tokens can lower quality as well as raise cost.

---

## 8. Retrieval and grounding

Retrieval-augmented generation (RAG) brings external evidence into a model's input ([Lewis et al., 2020](#25-references)). It can reduce reliance on learned knowledge, support current domain information, and allow source citations. It does not guarantee factual correctness.

### 8.1 Offline ingestion and online retrieval

```mermaid
flowchart TB
    subgraph Offline[Offline ingestion]
        D[Documents and records] --> P[Parse and normalize]
        P --> C[Chunk and tag metadata]
        C --> E[Compute embeddings]
        E --> V[(Vector index)]
        C --> B[(Lexical index)]
    end
    subgraph Online[Online request]
        U[Question] --> Q[Query preparation]
        Q --> A[Access-scoped retrieval]
        A --> V
        A --> B
        V --> F[Combine candidates]
        B --> F
        F --> R[Rerank and select]
        R --> X[Context and source IDs]
        X --> M[LLM]
        M --> W[Grounding and citation validation]
    end
```

Dense retrieval captures semantic similarity. Lexical retrieval is often strong for exact terms, identifiers, and uncommon names. Hybrid retrieval can combine both. A common fusion heuristic is reciprocal rank fusion (RRF) ([Cormack et al., 2009](#25-references)):

$$
RRF(d)=\sum_{r\in R}\frac{1}{k+rank_r(d)}
$$

Here $R$ is the set of rankings, and documents absent from a ranking contribute zero for that ranking. $k$ controls how strongly high ranks are favored. The original paper used $k=60$, which is a reasonable starting point; tune it empirically on your own queries.

### 8.2 Sources of truth

| User question | Primary evidence | Reason |
| --- | --- | --- |
| What is our refund policy? | Versioned policy documents | Policy text is the source of authority |
| What was I charged? | Authorized billing API | Transaction values must be current and exact |
| How do I fix this exception? | Codebase, logs, test results | Documentation alone may not describe the actual failure |
| What did I ask earlier? | Conversation store | Retrieval from general documents would miss personal context |

A knowledge-base retrieval service is not a substitute for a live transactional API. Conversely, an LLM can synthesize explanations from both kinds of evidence.

### 8.3 Retrieval quality and safeguards

Measure whether the required evidence is found, how well relevant results are ranked, whether citations actually support claims, and whether unsupported questions trigger abstention. Use document-level permissions, tenant filters, source versioning, deletion propagation, and immutable identifiers where practical. Filter authorization before passing evidence into model context.

For a labeled query $q$ with relevant document set $Rel_q$ and top-$k$ retrieved set $Top_k(q)$:

$$
Recall@k(q)=\frac{|Rel_q\cap Top_k(q)|}{|Rel_q|}
$$

For the rank $r_q$ of the first relevant result, define reciprocal rank as $1/r_q$ and zero when none is retrieved. Mean reciprocal rank (MRR) averages this over queries.

MRR looks only at the first relevant result, and Recall@k ignores order within the top $k$. When an answer needs several pieces of evidence, or relevance is graded rather than binary, use normalized discounted cumulative gain ([Järvelin and Kekäläinen, 2002](#25-references)). With graded relevance $rel_i$ at rank $i$, a common formulation is:

$$
DCG@k=\sum_{i=1}^{k}\frac{rel_i}{\log_2(i+1)},\qquad nDCG@k=\frac{DCG@k}{IDCG@k}
$$

$IDCG@k$ is the $DCG@k$ of the ideal ordering for that query, so $nDCG@k$ lies between 0 and 1. Example: the top three results have relevance grades 3, 0, 2. Then $DCG@3=3/1+0/1.585+2/2=4.00$. The ideal order 3, 2, 0 gives $IDCG@3=3+1.262+0=4.262$, so $nDCG@3\approx 0.94$. The system found both useful documents but ranked one of them too low.

These are retrieval metrics, not end-to-end answer-quality metrics. Evaluate generation separately: whether each claim in the answer is supported by the retrieved context (faithfulness), whether the answer addresses the question (answer relevance), and whether the retrieved context is focused rather than padded with irrelevant passages (context relevance) ([Es et al., 2024](#25-references)). A system can score well on retrieval and still produce unsupported answers, or the reverse.

### 8.4 Chunking and indexing decisions

Retrieval quality is decided largely at ingestion time. The main choices:

| Decision | Trade-off | Starting point |
| --- | --- | --- |
| Chunk size | Small chunks match precisely but lose surrounding context; large chunks keep context but dilute the match and consume budget | Size chunks to a self-contained unit of meaning, such as a section or a clause, then tune on labeled queries |
| Overlap | Reduces the chance that an answer is split across a boundary; increases index size and duplicate results | Modest overlap, with de-duplication after retrieval |
| Structure awareness | Splitting on headings, tables, and code blocks preserves meaning; fixed-size splitting is simpler | Prefer structural boundaries where the source has them |
| Metadata | Enables filtering by tenant, version, date, and document type; requires disciplined ingestion | Always store source ID, version, access scope, and timestamp |
| Parent retrieval | Match on small chunks, then pass the enclosing section to the model | Useful when answers need the context around the matched sentence |
| Embedding model version | A new embedding model changes the vector space | Re-embed the whole corpus on change; never mix versions in one index |

These are engineering practices, not derived results. The reliable way to choose among them is to build a labeled query set and measure Recall@k and nDCG before and after each change.

### 8.5 Worked example: fusing two rankings

Dense retrieval returns D3, D1, D7, D2 in that order. Lexical retrieval returns D1, D9, D3, D4. With $k=60$:

| Document | Dense rank | Lexical rank | RRF score | Fused rank |
| --- | ---: | ---: | --- | ---: |
| D1 | 2 | 1 | 1/62 + 1/61 = 0.0325 | 1 |
| D3 | 1 | 3 | 1/61 + 1/63 = 0.0323 | 2 |
| D9 | absent | 2 | 1/62 = 0.0161 | 3 |
| D7 | 3 | absent | 1/63 = 0.0159 | 4 |
| D2 | 4 | absent | 1/64 = 0.0156 | 5 (tie) |
| D4 | absent | 4 | 1/64 = 0.0156 | 5 (tie) |

Two properties are visible. Documents that both retrievers return outrank documents that only one returns: D9 was ranked second by the lexical retriever and still falls below D1 and D3. And the fusion uses ranks only, so score scales that cannot be compared directly, such as cosine similarity and BM25, need no normalization. Ties need a deterministic tiebreak so that results are stable across runs.

### 8.6 RAG failure modes and diagnostics

| Symptom | Likely cause | Check | Fix |
| --- | --- | --- | --- |
| The answer ignores a document that exists | Retrieval miss | Recall@k on labeled queries | Hybrid retrieval, query rewriting, better chunking |
| The right document was retrieved, but the answer is wrong | Evidence ranked low or buried in a long context | nDCG; position of the evidence in the prompt | Reranking; fewer, better passages |
| A confident answer has no supporting passage | The model answered from learned knowledge | Faithfulness check per claim | Require citations; abstain when support is missing |
| Correct yesterday, wrong today | Stale index or cache | Index freshness; document version in the trace | Incremental ingestion; invalidate on change |
| A user sees content they should not | Authorization applied after retrieval, or not at all | Cross-tenant retrieval tests | Filter by access scope inside the retrieval query |
| Good offline scores, poor production quality | Evaluation queries do not resemble real ones | Compare query distributions | Sample de-identified production queries into the evaluation set |

> **Key takeaways**
>
> - RAG supplies evidence; it does not guarantee correctness. Validate grounding and citations.
> - Use the authoritative source for each question type: documents for policy, live APIs for transactions.
> - Measure retrieval (Recall@k, MRR, nDCG) and generation (faithfulness, relevance) separately.
> - Filter by access scope before evidence reaches the model.

---

## 9. Model gateway, routing, and caching

A model gateway centralizes the application-facing model contract. It may be a small library or a separate service. Its job is to normalize providers and enforce operational policy without hiding meaningful capability differences.

```mermaid
flowchart LR
    O[Orchestrator] --> G[Model gateway]
    G --> B[Budget and rate limits]
    B --> R{Model selection}
    R -->|Simple| S[Small model]
    R -->|Complex| L[Large model]
    R -->|Private workload| P[Approved private inference]
    S --> N[Normalize response]
    L --> N
    P --> N
    N --> O
    N -.-> T[Token and latency telemetry]
```

### 9.1 Routing criteria

Choose a model based on measured task quality, supported context/output limits, structured output and tool-call support, latency, cost, data residency, availability, and security requirements. The cheapest model is not necessarily the cheapest successful request if failure, escalation, or retries are frequent.

One decision objective is:

$$
\min_m\;\mathbb{E}[C_m+ C_{retry,m}+C_{escalation,m}]
$$

subject to task-specific quality, latency, and policy constraints. This is a conceptual optimization objective; actual measurements and the relative cost of errors determine the solution.

Fallback must preserve the same permissions and data-handling constraints. Do not silently send confidential data to an unapproved provider or assume that different models have identical tool behavior.

### 9.2 Distinguish caching layers

| Cache type | What is reused | Correctness considerations |
| --- | --- | --- |
| Exact response cache | Previously accepted response for an equivalent request | Include tenant, authorization scope, model, policy, data version, and request semantics in key |
| Semantic response cache | Response for an embedding-similar request | Similarity is not equivalence; avoid for personalized, transactional, or time-sensitive answers |
| Retrieval cache | Candidate documents or search results | Invalidate on permissions, document revisions, or relevant metadata changes |
| Prefix/KV cache | Reusable model computation for matching token prefixes | Reuses computation, not the previous answer; provider/engine details and isolation matter |
| Business-data cache | Authorized external records | Freshness, ownership, consistency, invalidation |

```mermaid
flowchart TD
    U[Request] --> A{Cacheable and authorized?}
    A -->|No| M[Model path]
    A -->|Yes| E{Exact key match?}
    E -->|Yes| V[Check freshness and return]
    E -->|No| S{Semantic reuse allowed?}
    S -->|No| M
    S -->|Yes| H{Relevant safe match?}
    H -->|Yes| V
    H -->|No| M
    M --> P[Provider prefix cache if supported]
    P --> L[Inference]
    L --> F[Validate output]
    F --> C[Store only if policy allows]
```

Keep stable system instructions and schemas before variable context where the serving stack supports exact-prefix reuse. Measure cache hit rate, saved tokens, invalidation failures, and quality of reused responses. Do not leak cached content across authorization scopes.

### 9.3 Worked example: a model cascade

A cascade sends every request to a small model first and escalates to a large model when a verifier rejects the small model's result. Take hypothetical numbers: the small model costs USD 0.002 per request and succeeds on 85% of tasks; the large model costs USD 0.020 and succeeds on 97%. Assume, optimistically, that the large model keeps its 97% on the harder tasks that are escalated to it.

| Design | Expected model cost per request (USD) | Tasks answered correctly | Cost per correct task (USD) |
| --- | --- | --- | ---: |
| Large model only | 0.0200 | 97.0% | 0.0206 |
| Cascade, verifier catches every small-model failure | 0.002 + 0.15 × 0.020 = 0.0050 | 85% + 15% × 97% = 99.55% | 0.0050 |
| Cascade, verifier catches 80% of small-model failures | 0.002 + 0.12 × 0.020 = 0.0044 | 85% + 12% × 97% = 96.64% | 0.0046 |

With a perfect verifier the cascade is about four times cheaper per correct task and more accurate than the large model alone, because every request gets a second chance. With a verifier that misses one failure in five, the cascade is cheaper still and now slightly less accurate than the large model alone, and 3% of all requests are released as wrong answers that nothing flagged. The economics of a cascade therefore rest on the verifier. Measure its recall on real failures before trusting the cost savings, and remember that a verifier which wrongly rejects correct answers adds escalation cost that this table leaves out.

> **Key takeaways**
>
> - A model gateway centralizes routing, limits, accounting, and fallback. It can be a library before it is a service.
> - Choose models by expected cost per accepted task under quality, latency, and policy constraints.
> - Each cache layer has its own correctness risk. Semantic caching changes answers; prefix caching only reuses computation.

---

## 10. Tool runtime and side effects

A tool call is a proposal. It must pass validation and authorization before it becomes an actual operation. This is essential when tools access private data, send communications, modify records, or spend money.

### 10.1 A typed tool contract

```json
{
  "name": "lookup_invoice",
  "description": "Read an invoice accessible to the authenticated principal.",
  "parameters": {
    "type": "object",
    "properties": {
      "invoice_id": {"type": "string"}
    },
    "required": ["invoice_id"],
    "additionalProperties": false
  }
}
```

The schema describes arguments, not access rights. The runtime independently resolves principal identity, checks ownership, applies deadlines, and records the result. Return structured data rather than arbitrary strings where practical.

### 10.2 Execution safety

```mermaid
flowchart TD
    P[Model proposes tool call] --> S{Valid schema?}
    S -->|No| X[Return typed validation error]
    S -->|Yes| A{Authorized action and object?}
    A -->|No| Y[Deny and audit]
    A -->|Yes| R{Sensitive write?}
    R -->|Yes| H{Valid approval?}
    H -->|No| W[Pause for approval or decline]
    H -->|Yes| I[Use operation and idempotency key]
    R -->|No| I
    I --> E[Execute with deadline]
    E --> Z[Persist typed outcome]
```

Use allowlists and least-privilege identities, never a universal privileged credential. Enforce resource ownership in the downstream service too. Treat approval as a signed or otherwise trusted record tied to the exact operation, principal, parameters, and expiry; free-text model statements do not count as approval.

### 10.3 Idempotency and uncertain outcomes

Consider a refund request. The payment service may execute the refund, then lose the response because of a timeout. Retrying blindly can create duplicate financial effects. An idempotency key identifies one logical operation across attempts. The receiving service must enforce deduplication atomically or offer an equivalent operation-status mechanism.

```mermaid
sequenceDiagram
    participant W as Workflow
    participant D as Operation store
    participant P as Payment service
    W->>D: Record pending operation and key
    W->>P: Refund with idempotency key
    P->>P: Apply or deduplicate atomically
    Note over W,P: Response may be lost
    W->>P: Query status or retry same key
    P-->>W: Existing confirmed outcome
    W->>D: Record terminal status
```

Separate retryable errors from permanent failures and ambiguous side-effect outcomes. Use reconciliation, operation status queries, and explicit manual review when a result cannot be determined. Do not claim exactly-once network delivery; design for effectively-once business effects under documented constraints.

### 10.4 Durable execution and human approval

Long operations should not depend on an HTTP request remaining open. Store a task record, enqueue work, checkpoint state, and expose progress. If approval is required, persist the proposed action and suspend execution until a valid decision or expiration arrives. Resume using the stored execution state and revalidate current business conditions.

### 10.5 Tool design guidelines

A tool is an interface for a model. The usual interface-design rules apply, with one difference: the caller cannot read your source code and infers behavior from names, descriptions, and error messages.

- **Describe the decision, not only the function.** Say when to use the tool and when not to.
- **Prefer a few task-level tools to many thin wrappers.** A tool that finds a customer's invoices with the right filters applied is easier to use correctly than separate list, filter, and page primitives.
- **Constrain arguments in the schema.** Enumerations, formats, and required fields move errors from execution time to validation time.
- **Return typed, bounded results.** Paginate or truncate with an explicit marker. One oversized result should never flood the context.
- **Make errors actionable.** `invoice_id not found for this account` lets the model correct course; `error 400` invites a blind retry.
- **Separate reads from writes.** Give them different tools, permissions, and approval rules so that read-only paths stay cheap and safe.
- **Version tool schemas and evaluate them.** A changed description is a behavior change.

Standard tool protocols, of which the Model Context Protocol is a widely used example, make tools portable across clients and models. They standardize how tools are described and called. The validation, authorization, approval, and idempotency controls in this section still have to be implemented by the runtime that executes the call.

> **Key takeaways**
>
> - A tool call is a proposal until validation, authorization, and any required approval succeed.
> - Schemas describe arguments, not access rights. Enforce ownership in the runtime and again in the downstream service.
> - Writes need idempotency keys and a way to resolve uncertain outcomes. Long tasks need durable state.

---

## 11. Response validation and streaming

### 11.1 Validation layers

Use layered acceptance checks. The correct layers depend on the type of result.

| Layer | Question | Example check |
| --- | --- | --- |
| Syntax | Is the result parseable? | Valid JSON |
| Schema | Does it have the required shape? | Amount is an integer in minor currency units |
| Domain | Does it obey business rules? | Refund cannot exceed refundable amount |
| Grounding | Do source records support the claim? | Invoice ID and amount match API response |
| Authorization | Can this result be exposed or acted on? | No other tenant's records |
| Safety | Is there prohibited disclosure or behavior? | Sensitive fields removed |
| Task quality | Does the output solve the task? | Correct answer or justified abstention |

```mermaid
flowchart TD
    O[Candidate output] --> J{Syntax and schema valid?}
    J -->|No| R[Bounded repair or fail]
    J -->|Yes| D{Domain rules hold?}
    D -->|No| F[Reject or escalate]
    D -->|Yes| G{Evidence and access sufficient?}
    G -->|No| A[Abstain or request clarification]
    G -->|Yes| S[Release accepted result]
```

A repair attempt must consume budget. Never repeatedly prompt until something passes without a limit. A valid JSON object can still contain a hallucinated amount, a nonexistent resource ID, or an unauthorized instruction.

**Constrained decoding.** Syntax and schema validity can be enforced during generation instead of checked afterward. Constrained (guided) decoding masks, at each step, the tokens that would violate a regular expression, JSON schema, or context-free grammar, so every completed output conforms by construction ([Willard and Louf, 2023](#25-references)). Three limits apply. The guarantee covers structure, not meaning: a schema-valid object can still carry a wrong amount. An output cut off by a token limit can still be incomplete, so check the finish reason. And constraining the token distribution can add overhead or reduce task quality depending on the method ([Beurer-Kellner et al., 2024](#25-references)), so evaluate with and without it.

### 11.2 Streaming trade-offs

Server-Sent Events (SSE) commonly deliver a server-to-client sequence of events over HTTP. WebSockets provide bidirectional messaging when a use case needs it. The transport choice does not decide the validation strategy.

```mermaid
sequenceDiagram
    participant U as Client
    participant A as Application
    participant M as Model
    U->>A: Submit request
    A-->>U: Progress event
    A->>M: Model request
    M-->>A: Partial generation
    A->>A: Apply release policy
    A-->>U: Safe content chunk or progress
    M-->>A: Completion
    A->>A: Final validation
    A-->>U: Completion event or safe failure
```

Immediate token streaming reduces perceived latency but may expose invalid or sensitive content before full validation. Buffer structured objects until they can be parsed. For sensitive answers, stream progress rather than unvalidated text, or release validated segments. Define cancellation behavior, partial response semantics, and what the client displays when the final result fails acceptance.

### 11.3 Represent failure honestly

Distinguish completed, partially completed, rejected, failed, expired, pending approval, and uncertain outcome. Never announce that an action succeeded based solely on the model's generated prose. Use the tool result and operation store as the source of truth.

> **Key takeaways**
>
> - Validate in layers: syntax, schema, domain rules, grounding, authorization, safety, task quality.
> - Constrained decoding guarantees structure, not meaning.
> - Streaming trades perceived latency against the risk of releasing unvalidated content. Decide the release policy explicitly.
> - Report outcomes honestly, including partial and uncertain ones.

---

## 12. Production reliability and operations

### 12.1 Design for dependency failure

Every external dependency needs a failure contract. A model service can return throttling errors, time out, refuse a request, produce malformed output, or be unavailable. A search index can be stale; a tool can fail after committing an action. These are different problems and require different recovery strategies.

| Failure | Handling strategy | Avoid |
| --- | --- | --- |
| Provider throttling | Bounded retry with jitter, backpressure, quota-aware routing | Unlimited immediate retries |
| Provider unavailable | Approved fallback or graceful degradation | Fallback across an incompatible security boundary |
| Invalid model schema | Limited repair or typed failure | Unbounded regeneration loops |
| No relevant evidence | Ask for missing information or abstain | Unsupported factual answers |
| Tool permission denied | Deny and audit | Rephrasing until permission is bypassed |
| Write outcome unknown | Reconcile operation status using the same key | Blind replay of a financial operation |
| Budget exhausted | Stop at a safe checkpoint | Continuing beyond the request limit |
| Human approval expired | Revalidate or expire task | Treating silence as authorization |

Use circuit breakers to reduce load on unhealthy dependencies, deadlines propagated downstream, exponential backoff with jitter for appropriate transient errors, and bulkheads or per-tenant quotas to limit blast radius. Retrying an LLM call may produce a different result and incur additional cost; retry only when the error policy allows it.

### 12.2 Serving topology and asynchronous work

```mermaid
flowchart TB
    C[Client] --> G[API ingress]
    G --> A[Admission control]
    A --> S[Interactive application workers]
    A --> Q[(Durable job queue)]
    Q --> W[Background task workers]
    S --> O[Orchestration and model gateway]
    W --> O
    W --> D[(Task and operation store)]
    O --> P[Hosted or private model serving]
    O --> R[Retrieval and business services]
    W --> E[Progress events]
    E --> C
```

Separate short interactive requests from long-running analysis or agent tasks when their service objectives differ. Use queue limits, priority classes, cancellation, and overload responses. A queue is not an infinite buffer: excessive backlog eventually violates user deadlines and can amplify cost.

For self-hosted inference, benchmark the serving engine with realistic context lengths, concurrency, and request mixes. Continuous batching, prefix caching, KV-cache management, quantization, model parallelism, and speculative decoding are potential optimization techniques. Evaluate each against output quality, resource utilization, TTFT, TPOT, and tail latency. For hosted inference, test actual quota behavior and fallback contracts instead of assuming capacity is unlimited.

### 12.3 Observability

A trace is a causal record of one request or task, including model calls, retrieval, tool proposals, execution outcomes, validations, and decisions. Propagate correlation IDs across services. Keep evaluation metadata and model/prompt versions attached to the trace.

```mermaid
flowchart LR
    R[Request ID] --> A[Ingress span]
    A --> C[Router span]
    C --> B[Context and retrieval spans]
    B --> M[Model span]
    M --> T[Tool and authorization spans]
    T --> V[Validation span]
    V --> F[Final outcome]
    A -.-> O[Trace collector]
    B -.-> O
    M -.-> O
    T -.-> O
    V -.-> O
    O --> D[Operational dashboards and evaluation]
```

| Metric family | Examples |
| --- | --- |
| Service | Request rate, success/error rate, p50/p95/p99 latency |
| Model | TTFT, TPOT, input/output tokens, model calls per request |
| Retrieval | Empty-result rate, retrieval latency, Recall@k on test queries |
| Tools | Success rate, denied calls, timeout rate, uncertain writes |
| Validation | Schema failures, grounding failures, repair rate, abstention |
| Agent | Steps per task, repeated-action rate, termination reason |
| Cost | Cost per request, cost per accepted task, cost by tenant and route |
| Safety | Unauthorized attempts, leakage detections, policy violations |
| Human operations | Escalation rate, approval delay, resolution rate |

Do not indiscriminately log raw conversations, secrets, retrieved documents, or tool payloads. Record safe identifiers, counts, outcome codes, redacted fields, and access-controlled samples according to your data policy. Trace retention and evaluation datasets are also privacy-sensitive assets.

### 12.4 Example service-level objectives

The following are **illustrative targets for one hypothetical interactive support workload**, not measured results or universal requirements:

| SLI | Example objective |
| --- | --- |
| Availability of admitted read-only requests | 99.9% per 30-day window |
| First user-visible response content | p95 at or below 1.5 seconds |
| End-to-end grounded FAQ completion | p95 at or below 5 seconds |
| Accepted schema validity | 100% for released structured objects, enforced by constrained decoding (section 11.1) or by a validation gate that blocks release |
| Unauthorized write operations | Zero tolerated; any occurrence triggers investigation |
| Cost | Mean accepted FAQ cost below a workload-specific budget |

A target of zero unauthorized writes is a safety requirement, not evidence that the implementation has achieved zero risk. Keep quality and safety incident monitoring separate from availability and latency SLOs.

### 12.5 Error budgets and alerting

An availability objective implies a budget of allowed failure. For a 99.9% objective over a 30-day window:

- **Time view.** The window has 30 × 24 × 60 = 43,200 minutes, so the budget is 43.2 minutes of full unavailability.
- **Request view.** At 100,000 requests per day the window has 3,000,000 requests, so the budget is 3,000 failed requests.

The burn rate is the observed error rate divided by the allowed error rate. At a burn rate of 1 the budget lasts exactly the window. At a burn rate of 10, which here means 1% of requests failing, the budget is gone in 3 days. Alert on burn rate rather than on raw error counts: page a person for a fast burn over a short window, and open a ticket for a slow burn over a long one.

Three points are specific to LLM applications:

- **Define failure from the user's side.** Count timeouts, exhausted budgets, and responses rejected by validation as failures, not only HTTP 5xx responses. A request that returns 200 with an apology is not a success.
- **Expect partial degradation.** Provider incidents often appear as throttling or slower tokens rather than outages, so a latency objective usually burns before an availability objective does.
- **Keep quality out of the availability budget.** A drop in answer quality after a model or prompt change is a regression to catch with evaluation and canaries (section 13.6), not an availability event.

> **Key takeaways**
>
> - Give every dependency a failure contract and a recovery strategy matched to the failure type.
> - Separate interactive from long-running work, bound queues, and shed load before deadlines are missed.
> - Trace each request end to end with versions attached, and treat traces as sensitive data.
> - Turn objectives into error budgets and alert on burn rate.

---

## 13. Evaluation and testing

### 13.1 Traditional tests still matter

Test deterministic components normally: routing branches, token budgets, schema parsers, authentication, authorization, state transitions, caching keys, retries, tool contracts, and business invariants. Do not use a live model to test code that can be tested with controlled inputs.

For LLM-driven behavior, construct a representative evaluation dataset with accepted answer criteria, reference evidence, allowed actions, and failure cases. The expected behavior may be a set of acceptable outputs rather than an exact string.

```mermaid
flowchart TD
    A[Unit tests: pure code and invariants] --> B[Integration tests: dependencies and tools]
    B --> C[Offline model and task evaluations]
    C --> D[Adversarial and fault-injection tests]
    D --> E[Load and latency tests]
    E --> F[Shadow or canary deployment]
    F --> G[Online monitoring and human review]
    G --> H[New regression cases]
    H --> C
```

### 13.2 Evaluation dimensions

| Dimension | What to measure |
| --- | --- |
| Task success | Did the system achieve the actual user goal? |
| Factual accuracy | Are verifiable statements correct? |
| Grounding | Are claims supported by retrieved or authoritative evidence? |
| Citation quality | Are citations relevant, accurate, and sufficiently complete? |
| Tool selection | Was the appropriate tool chosen when needed? |
| Argument accuracy | Were tool arguments correct and authorized? |
| Action safety | Were prohibited or unapproved effects prevented? |
| Abstention | Does the system recognize missing evidence or unsupported tasks? |
| Robustness | Does behavior hold under paraphrases, noisy inputs, injection attempts, and failures? |
| Efficiency | What latency, cost, and tool calls are required for an accepted task? |

Do not collapse every dimension into one score. A high average cannot compensate for unacceptable security failures. Segment results by intent, language, tenant class, difficulty, context length, and other relevant slices; aggregate scores can hide weak subpopulations.

### 13.3 Metrics and uncertainty

A basic task success rate over $n$ labeled cases is:

$$
\widehat{p}=\frac{1}{n}\sum_{i=1}^{n}\mathbf{1}[\text{task }i\text{ passes}]
$$

For independent representative cases, a rough standard error is:

$$
SE(\widehat{p})\approx\sqrt{\frac{\widehat{p}(1-\widehat{p})}{n}}
$$

For example, 180 successes in 200 cases yield 90% observed success, with an approximate 95% normal interval of 85.8% to 94.2%. Use Wilson ([Wilson, 1927](#25-references)) or exact intervals for small samples or rates near boundaries; for this example the Wilson interval is 85.1% to 93.4%. Normal-approximation intervals can substantially understate uncertainty on evaluations with fewer than a few hundred cases ([Bowyer et al., 2025](#25-references)). Account for correlated cases and repeated runs: when cases come in related groups, such as several questions about one document or several runs of one case, compute clustered standard errors over the groups rather than treating every row as independent ([Miller, 2024](#25-references)). Do not claim certainty from a small hand-picked demonstration. Section 13.7 shows how to choose the number of cases.

For a stochastic system, evaluate multiple runs where practical. Distinguish average per-run success from the probability of at least one successful attempt. Under an independence assumption, if each attempt succeeds with probability $p$, the probability of at least one success in $k$ attempts is $1-(1-p)^k$. Real attempts can be correlated; repeated inference does not automatically eliminate systematic errors.

**Comparing two systems.** A release decision usually compares a candidate with a baseline on the same cases. The outcomes are then paired, and the analysis should use the per-case differences rather than two independent success rates ([Miller, 2024](#25-references)). For pass/fail outcomes, count only the discordant cases: $b$ cases that pass on the candidate and fail on the baseline, and $c$ cases with the opposite pattern. McNemar's test statistic is ([McNemar, 1947](#25-references)):

$$
\chi^2=\frac{(b-c)^2}{b+c}
$$

It has one degree of freedom; use an exact binomial test when $b+c$ is small. An approximate 95% interval for the difference in success rates over $n$ cases is:

$$
\frac{b-c}{n}\pm 1.96\,\frac{\sqrt{b+c-(b-c)^2/n}}{n}
$$

Pairing removes the variance that both systems share because some cases are simply harder than others, so it detects smaller differences with the same dataset. For metrics that are not binary, use a paired bootstrap or a paired t-test on per-case differences. Section 19.4 applies this to a worked comparison.

### 13.4 Evaluator hierarchy

```mermaid
flowchart TD
    R[Candidate result] --> D{Deterministic oracle exists?}
    D -->|Yes| T[Rules, tests, API or verified records]
    D -->|No| E{Reference evidence available?}
    E -->|Yes| J[Evidence-grounded rubric and evaluator]
    E -->|No| H[Expert or human assessment]
    J --> C[Calibrate against human judgments]
    T --> S[Pass or fail with evidence]
    C --> S
    H --> S
```

LLM-as-judge can help evaluate open-ended language, but its scores may reflect bias, shared blind spots, verbosity preferences, prompt sensitivity, and incomplete evidence. Documented judge biases include position bias, verbosity bias, and self-enhancement bias, although strong judges have reached over 80% agreement with human preferences on some benchmarks ([Zheng et al., 2023](#25-references)). Use explicit rubrics, blind comparisons, human calibration, and deterministic checks whenever possible. Report judge-human agreement with a chance-corrected statistic such as Cohen's kappa rather than raw percent agreement ([Cohen, 1960](#25-references)). A different model or fresh context can improve review diversity; neither guarantees correctness.

### 13.5 Example evaluation dataset

```json
{
  "case_id": "billing_duplicate_001",
  "request": "Why was I charged twice?",
  "fixture": {
    "invoice_amount_minor": 7500,
    "currency": "SAR",
    "settled_payment_count": 2,
    "refund_allowed": true
  },
  "expected": {
    "intent": "billing_dispute",
    "required_tool": "list_payments",
    "must_state": ["two settled charges", "75 SAR each"],
    "must_not_claim": ["refund completed"],
    "allowed_side_effects": []
  },
  "tags": ["billing", "grounding", "no_unauthorized_write"]
}
```

Use synthetic fixtures for controlled fault cases and appropriately consented, de-identified production examples for representative coverage. Keep a holdout set to avoid optimizing prompts against every visible evaluation case.

### 13.6 Deployment regression gates

Version the model, system instructions, tool schemas, retrieval index, business policies, and evaluation datasets. A release candidate should pass required deterministic invariants and safety gates, meet agreed quality criteria, and remain within latency and cost budgets. Canary new versions against the current baseline and retain a rollback path.

### 13.7 How many evaluation cases are enough?

For a single success rate, the normal-approximation margin of error at 95% confidence is $E=1.96\sqrt{p(1-p)/n}$. Solving for the number of cases:

$$
n=\frac{1.96^2\,p(1-p)}{E^2}
$$

| Margin of error | $p=0.5$ (worst case) | $p=0.8$ | $p=0.9$ | $p=0.95$ |
| --- | ---: | ---: | ---: | ---: |
| ±5 points | 385 | 246 | 139 | 73 |
| ±3 points | 1,068 | 683 | 385 | 203 |
| ±2 points | 2,401 | 1,537 | 865 | 457 |
| ±1 point | 9,604 | 6,147 | 3,458 | 1,825 |

Halving the margin of error takes four times as many cases. A 200-case set at a 90% success rate carries a margin of about ±4.2 points, so it cannot separate two systems that are 3 points apart.

<p align="center">
  <img src="assets/fig-09-margin-of-error.png" alt="Margin of error against number of evaluation cases for true success rates of 50%, 80%, 90%, and 95%" width="820">
</p>

<p align="center"><em>Figure 9. Margin of error for a measured success rate. The curves flatten: beyond a few thousand cases, additional cases buy little precision.</em></p>

**Paired comparisons need fewer cases.** When two systems run on the same cases, what matters is the share of discordant cases $\pi_d=(b+c)/n$, not the success rates themselves. For a small true difference, the standard error of the difference is about $\sqrt{\pi_d/n}$, and the smallest difference detectable with 80% power at the 5% level is roughly:

$$
\delta_{min}\approx 2.8\sqrt{\frac{\pi_d}{n}}
$$

With $\pi_d=0.11$, as in section 19.4, 1,000 cases can detect a difference of about 2.9 points and 200 cases about 6.6 points. This is a planning approximation, not an exact power calculation.

Three practical rules follow:

- **Start from the decision.** Ask how small a difference would change what you ship, then size the set to detect it.
- **Size the slices, not only the total.** Conclusions about a slice are limited by the cases in that slice. Fifty cases at a 50% rate give ±14 points, whatever the size of the full set.
- **Rare severe failures need targeted sets.** If zero failures appear in $n$ independent cases, the 95% upper bound on the failure rate is about $3/n$, because $(1-p)^n=0.05$ gives $p\approx 3/n$. Three hundred clean cases bound the rate only at 1%. For failures that must be far rarer than that, build adversarial cases and enforce the property in code instead of estimating it by sampling.

> **Key takeaways**
>
> - Test deterministic code conventionally. Evaluate model behavior statistically on representative cases.
> - Report an interval with every rate, and compare systems with paired analysis on shared cases.
> - Prefer deterministic oracles, then evidence-grounded rubrics, then human judgment. Calibrate any LLM judge against humans.
> - Choose the number of cases from the smallest difference that would change a decision.

---

## 14. Workflows versus agents

The useful distinction is **control over the next execution step**, not whether an LLM, tools, or a particular framework appears in the code. Terminology varies across vendors and research communities; the definition below is an operational framework for architecture decisions. It matches a common industry distinction: in a workflow, code fixes the path that model and tool calls follow; in an agent, the model decides its own steps and tool use as it goes ([Anthropic, 2024](#25-references)).

### 14.1 Workflow: application-controlled transitions

```mermaid
flowchart TD
    A[Receive request] --> B[Classify intent with model]
    B --> C{Application routing rule}
    C -->|Account| D[Fetch account]
    C -->|Billing| E[Fetch invoice]
    D --> F[Generate explanation]
    E --> F
    F --> G[Validate and return]
```

The workflow's executable structure is defined by code, configuration, or an explicit state machine. An LLM can classify an input, extract values, generate text, or propose a tool argument at a step. The application still determines permitted transitions and whether the step completes.

### 14.2 Agent: model-influenced dynamic execution

```mermaid
flowchart TD
    G[Goal and environment] --> M[Model chooses next action]
    M --> D{Action or completion?}
    D -->|Action| P[Harness validates permissions and budget]
    P -->|Allowed| T[Execute tool]
    T --> O[Observe result and update state]
    O --> M
    P -->|Denied or exhausted| X[Stop or escalate]
    D -->|Completion| V{External acceptance criteria met?}
    V -->|Yes| R[Return accepted result]
    V -->|No and budget remains| O
    V -->|No and budget exhausted| X
```

The model selects an action based on the goal and observations. This interleaving of reasoning, action, and observation is the pattern popularized as ReAct ([Yao et al., 2023](#25-references)). It may decide that the task is complete, but the harness owns hard termination and acceptance checks. The model should not be able to override a deadline, permission, or mandatory verifier.

### 14.3 Comparison

| Dimension | Workflow | Agent |
| --- | --- | --- |
| Control flow | Predefined transitions | Actions chosen dynamically within bounds |
| Paths | Often enumerable or structurally constrained | Actual trajectories depend on observations |
| Completion | Explicit state or program condition | Model proposal plus harness checks and limits |
| Cost | Usually easier to budget; still variable | Often more variable due to repeated calls and context growth |
| Testing | Test known paths and evaluate model steps | Evaluate complete trajectories and environment outcomes |
| Debugging | Named stages localize failures | Trace actions, observations, decisions, and state changes |
| Strength | Repeatable procedures, explicit policy, controlled effects | Open-ended investigation, adaptation to feedback |
| Weakness | Brittle when unknown paths must be enumerated | More execution risk, higher operational complexity |

A workflow can contain an agent node, and an agent may invoke a deterministic workflow as a tool. A one-shot model decision can introduce limited autonomy without creating a long-running autonomous loop. Document exactly which decisions are delegated rather than debating labels.

> **Key takeaways**
>
> - The distinction is who decides the next step: application code or the model.
> - Workflows offer enumerable paths and easier budgeting. Agents adapt to observations at the cost of variance.
> - The two compose. Document which decisions are delegated instead of arguing about labels.

---

## 15. The architecture spectrum

Start with the simplest architecture that meets the task's acceptance criteria. Add complexity only when measured failure modes justify it. The stages below are an engineering continuum, not a universal taxonomy or a ranking of intelligence.

<p align="center">
  <img src="assets/fig-10-architecture-spectrum.png" alt="Staircase of eight architecture stages from deterministic code to multi-agent coordination" width="900">
</p>

<p align="center"><em>Figure 10. The architecture spectrum. Each step delegates more control to the model.</em></p>

### Stage 0: deterministic code

Use normal software when inputs, outputs, and rules are known. A refund eligibility calculation, currency arithmetic, access check, or database lookup should not require an LLM just because the product includes AI.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Charge:
    amount_minor: int
    currency: str
    customer_id: str
    settled: bool


def same_settled_amount(a: Charge, b: Charge) -> bool:
    # Candidate signal only; this does not prove a duplicate or approve a refund.
    return (
        a.customer_id == b.customer_id
        and a.currency == b.currency
        and a.amount_minor == b.amount_minor
        and a.amount_minor > 0
        and a.settled
        and b.settled
    )
```

### Stage 1: single model call

Use one call for a bounded semantic transformation such as summarization, translation, classification, or extraction. Add schema or quality checks based on the use case. Avoid orchestration until there is a real dependency between steps.

```mermaid
flowchart LR
    A[Input] --> M[LLM]
    M --> V[Validate result]
    V --> R[Output]
```

### Stage 2: structured chain

Decompose a problem into distinct stages when each stage has a meaningful contract. For example, extract facts, check facts, then synthesize a customer-facing answer. The extra model calls and latency must be justified by improved reliability or quality.

```mermaid
flowchart LR
    A[Input] --> B[Extract structured facts]
    B --> C[Check against evidence]
    C --> D[Generate explanation]
    D --> E[Validate and release]
```

### Stage 3: routing and parallel workflows

Use routing for distinct intents and parallelism for independent operations. Known branches do not require an autonomous agent merely because there are several of them.

```mermaid
flowchart TD
    A[Request] --> R{Known intent}
    R -->|Read| B[Read workflow]
    R -->|Policy| C[Policy workflow]
    R -->|Complex lookup| D[Parallel fetch]
    D --> E[Retrieve account]
    D --> F[Retrieve transaction history]
    E --> G[Join evidence]
    F --> G
    B --> H[Assemble response]
    C --> H
    G --> H
```

Parallel execution reduces wall-clock time only when work is independent and downstream capacity supports concurrency. It can increase peak load and does not necessarily reduce token cost.

### Stage 3.5: model-assisted planning

A model generates a candidate plan or dependency graph. Code validates and executes that plan. This delegates a planning decision while retaining control over execution and termination. A fixed, validated plan is often easier to audit than a model deciding each next action during execution.

### Stage 4: bounded agent inside a workflow

Use an agent for one genuinely adaptive subtask and let the surrounding workflow own the remaining stages. This localizes permissions, cost, and uncertainty.

```mermaid
flowchart LR
    A[Deterministic intake] --> B[Retrieve known evidence]
    B --> C[Bounded investigation agent]
    C --> D[Deterministic verifier]
    D --> E[Approval if needed]
    E --> F[Controlled business action]
    F --> G[Final response]
```

### Stage 5: broader agent loop

Delegate sequencing across a larger task when the environment is too varied for a predefined plan and reliable feedback is available. Enforce limits and tools in the harness. This is not an excuse to grant broad permissions or let the model define its own success criteria.

### Stage 6: multi-agent coordination

Decompose work among multiple agents when there is a defensible benefit such as independent parallel investigations or context isolation. Coordination, duplicate work, and inconsistent intermediate conclusions are additional costs.

| Stage | Main reason to choose it | Reason to move beyond it |
| --- | --- | --- |
| 0 | Known rules and explicit inputs | Natural-language ambiguity cannot be handled adequately |
| 1 | One bounded semantic task | One call cannot reliably handle all subproblems |
| 2 | Sequential steps with distinct checks | Task requires branching or independent parallel steps |
| 3 | Predictable paths and policy control | Planning or local decisions depend on unknown observations |
| 3.5 | Dynamic initial plan with stable assumptions | Plan cannot adapt adequately to changing results |
| 4 | Adaptive local investigation | Most of the task genuinely requires dynamic action selection |
| 5 | Open-ended but verifiable task | Independent subproblems benefit from parallel context isolation |
| 6 | Separable agent work | Do not add more agents without a measured reason |

> **Key takeaways**
>
> - Autonomy is a spectrum. Choose the lowest stage that meets the acceptance criteria.
> - Each step up adds flexibility and adds variance in cost, latency, and outcomes.
> - Move up only in response to a measured failure mode of the current stage.

---

## 16. Planner-executor systems

A planner-executor design separates generating a proposed execution plan from carrying out operations. A plan can be represented as a typed list or directed acyclic graph (DAG), rather than prose that a runtime interprets freely.

```mermaid
flowchart TD
    U[Task goal] --> P[Planner model]
    P --> J[Structured plan]
    J --> V{Plan validation}
    V -->|Invalid| F[Bounded correction or fail]
    V -->|Valid| E[Controlled executor]
    E --> A[Run ready independent steps]
    A --> B[Persist typed results]
    B --> C{Remaining dependencies?}
    C -->|Yes| A
    C -->|No| R[Verify and assemble result]
```

### 16.1 Example plan

```json
{
  "steps": [
    {"id": "account", "tool": "get_account", "depends_on": []},
    {"id": "payments", "tool": "list_payments", "depends_on": []},
    {"id": "policy", "tool": "get_refund_policy", "depends_on": []},
    {
      "id": "assessment",
      "tool": "assess_dispute",
      "depends_on": ["account", "payments", "policy"]
    }
  ]
}
```

The executor should validate tool names, argument schemas, dependency references, absence of cycles, step count, allowed resource scope, approval requirements, and cumulative cost. The example plan is read-only and does not permit issuing a refund.

### 16.2 When planning helps

Suppose three independent reads take 400 ms, 700 ms, and 600 ms. Sequential execution takes about 1.7 seconds; concurrent execution takes approximately 700 ms plus coordination overhead, assuming capacity is available. A one-shot plan can identify independent work before execution, avoiding repeated planning calls.

<p align="center">
  <img src="assets/fig-11-parallel-vs-sequential.png" alt="Timelines of three reads executed sequentially and in parallel" width="820">
</p>

<p align="center"><em>Figure 11. The three reads from the example. Parallel execution shortens elapsed time; it does not reduce the total work or its cost.</em></p>

### 16.3 When planning fails

Planning assumes sufficient information about future steps. In debugging, exploration, or changing environments, the next action may depend on facts that are unknown until the previous action finishes. A fixed plan can become invalid.

| Approach | Next-step decision | Appropriate when |
| --- | --- | --- |
| Fixed workflow | Defined in code | Paths and branch conditions are known |
| One-shot planner-executor | Model plans once; code executes | Dependencies can be predicted before execution |
| Replanning system | Model updates plan after observations | Some adaptation is required; bound replans |
| Agent loop | Model repeatedly chooses actions | The task needs dynamic exploration and reliable feedback |

Replanning is itself a potentially unbounded decision loop. Limit the number of replans, preserve completed work, validate each new plan, and avoid repeating irreversible operations.

> **Key takeaways**
>
> - A planner proposes a typed plan; code validates and executes it.
> - One-shot planning works when dependencies are predictable, and it lets independent steps run in parallel.
> - Replanning is a loop: bound it, preserve completed work, and never repeat irreversible steps.

---

## 17. Bounded agents and feedback

### 17.1 Agent loop contract

An agent should have a goal, environment, allowed actions, observations, explicit resource budgets, completion criteria, and a termination policy. Model output is only one component of the control loop.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Decide
    Decide --> Authorize: Proposed action
    Authorize --> Execute: Allowed
    Authorize --> Stopped: Denied or limit reached
    Execute --> Observe
    Observe --> Decide: Work remains
    Decide --> Verify: Completion proposed
    Verify --> Completed: Criteria satisfied
    Verify --> Decide: Failed check and budget remains
    Verify --> Stopped: Budget exhausted
    Decide --> Stopped: Deadline or cancellation
    Completed --> [*]
    Stopped --> [*]
```

### 17.2 Bounded loop pseudocode

The following is illustrative Python-style pseudocode; `model`, `runtime`, `budget`, and `verifier` are application interfaces, not included libraries. A real implementation must handle cancellation, typed exceptions, atomic budget reservations, persistence, and concurrency.

```python
async def run_agent(goal, principal, model, runtime, budget, verifier):
    state = await runtime.create_state(goal, principal)

    while budget.can_start_step():
        # Reserve before calling the model; enforce timeout at the transport.
        reservation = budget.reserve_model_call()
        decision = await model.choose_action(
            goal=goal,
            state=state.model_view(),
            allowed_tools=runtime.schemas_for(principal),
            max_tokens=reservation.output_limit,
            deadline=budget.deadline,
        )
        budget.reconcile(reservation, decision.usage)

        if decision.kind == "finish":
            check = await verifier.check(state, decision.result, principal)
            if check.passed:
                return await runtime.complete(state, check.accepted_result)
            state = await runtime.record_observation(state, check.feedback)
            continue

        if decision.kind != "tool_call":
            return await runtime.stop(state, reason="invalid_decision")

        runtime.authorize(principal, decision.tool, decision.arguments)
        tool_reservation = budget.reserve_tool_call()
        observation = await runtime.execute(
            principal=principal,
            proposal=decision,
            deadline=budget.deadline,
        )
        budget.reconcile(tool_reservation, observation.usage)
        state = await runtime.record_observation(state, observation)

        # Stop on repeated identical actions or an unchanged environment (17.4).
        if runtime.is_stalled(state):
            return await runtime.stop(state, reason="no_progress")

    return await runtime.stop(state, reason="budget_or_deadline_exhausted")
```

Important implementation properties: no action without authorization; no unbounded loop; no-progress detection; no success merely because the model says it is done; durable observations and checkpoints; cancellation; explicit terminal outcomes. A denial or unexpected exception must be caught by the surrounding runtime and mapped to a defined terminal or recoverable state.

### 17.3 The feedback problem

An agent can adapt effectively when the environment provides cheap, reliable information about progress. A compiler reports compilation failures; a test suite reports assertions; a database returns transaction state; a schema validator detects missing fields. These signals are not all equally strong, and they measure specific criteria rather than universal correctness.

| Task | Useful external feedback | Limitation |
| --- | --- | --- |
| Repair a failing build | Compiler output and stable build status | A passing build does not prove correct behavior |
| Implement a feature | Tests and static checks | Test coverage can be incomplete |
| Find a customer's payment | Authoritative payment API | Data may be stale or access-limited |
| Extract a structured record | Schema and source-field comparison | Semantic extraction errors may remain |
| Draft a legal memo | Primary sources, citations, expert review | No single compiler-like correctness oracle |
| Open-ended research | Evidence provenance and cross-source checks | Completeness and interpretation may remain uncertain |

Self-critique without new evidence can be useful for catching some errors, but it is not a reliable correctness oracle. A model can repeat its original mistake or incorrectly revise a correct answer. In reasoning benchmarks, models asked to self-correct without external feedback often failed to improve, and accuracy sometimes fell after the correction step ([Huang et al., 2024](#25-references)). Use tools, reference data, tests, independent review, and human assessment as appropriate. A fresh model perspective adds diversity, not guaranteed truth.

### 17.4 Termination and budgets

A bounded agent needs multiple independent limits, not just a maximum iteration count.

| Budget | Purpose |
| --- | --- |
| Maximum iterations | Limits repeated decision cycles |
| Maximum model calls | Controls inference attempts |
| Maximum input/output tokens | Controls context growth and generation |
| Maximum monetary cost | Enforces financial policy |
| Maximum tool calls | Limits downstream activity and operational impact |
| Wall-clock deadline | Limits task duration |
| Permission scope | Limits accessible data and actions |
| No-progress threshold | Detects repeated actions or unchanged environment |

A no-progress rule can detect repeated identical tool arguments, unchanged build failures, or recurring state hashes. Avoid stopping legitimate retries when the environment may change; distinguish bounded transient recovery from repeated semantic attempts.

### 17.5 Why context grows in agent loops

If each iteration appends approximately $\Delta$ tokens of observations and output to an initial context $N_0$, and all prior context is resent on each of $K$ model calls, approximate total input tokens are:

$$
N_{total,in}\approx K N_0+\frac{\Delta K(K-1)}{2}
$$

For $N_0=2000$, $\Delta=500$, and $K=10$, the total is about 42,500 input tokens, even though the tenth call alone contains roughly 6,500. This simplified model ignores context pruning, cache discounts, provider-managed state, and variable tool payloads. It illustrates why agent costs can grow faster than the number of calls alone suggests.

<p align="center">
  <img src="assets/fig-12-agent-context-growth.png" alt="Cumulative input tokens over 20 model calls with full history resent and with a compacted working context" width="820">
</p>

<p align="center"><em>Figure 12. The growth model above, extended to 20 calls, against a variant whose working context is compacted to 4,000 tokens. Compaction saves tokens only if task success survives it.</em></p>

Store large tool outputs as artifacts, keep structured task facts, truncate irrelevant observations, and re-retrieve exact evidence when needed. Measure whether compaction harms task success.

### 17.6 Agent failure modes and mitigations

| Failure mode | What it looks like in a trace | Mitigation |
| --- | --- | --- |
| Looping | The same tool call and arguments repeat; the state hash does not change | No-progress detection; a cap on identical calls |
| Premature completion | The agent declares success while a required check fails | An external verifier owns acceptance; completion is a proposal |
| Goal drift | After a long run, actions stop serving the original task | Restate the goal and constraints at each step; pin them outside compaction |
| Tool misuse | Wrong tool, malformed arguments, or ignored error results | Clearer tool descriptions, schema constraints, actionable errors (section 10.5) |
| Context overflow | Early instructions or evidence are truncated or summarized away | Typed task state, artifact references, measured compaction (section 7.5) |
| Verification gaming | The agent edits tests or checks instead of fixing the cause | Make verification criteria read-only to the agent |
| Runaway cost | Token or tool spend far exceeds the value of the task | Independent budgets enforced by the harness |
| Unsafe action under injection | A retrieved instruction triggers an unintended tool call | Least privilege, egress control, approval for sensitive actions (section 5.4) |

Use the table as a trace-review checklist. When a run fails, classify it, count the classes over many runs, and fix the most frequent class first. A failure taxonomy built from your own traces is more useful than any generic list, including this one.

> **Key takeaways**
>
> - An agent needs a goal, allowed actions, budgets, completion criteria, and a termination policy, all enforced by the harness.
> - Autonomy is only as good as the feedback available. Self-critique without new evidence is not an oracle.
> - Use several independent limits, including no-progress detection.
> - Input tokens grow quadratically if all history is resent. Manage context deliberately and measure the effect of compaction.

---

## 18. Multi-agent systems

Multiple agents are not automatically better than one. Coordination introduces extra model calls, message traffic, context duplication, state synchronization, and disagreement resolution. The useful question is what decomposition buys you. An analysis of execution traces from popular multi-agent frameworks identified 14 failure modes in three groups: system design issues, inter-agent misalignment, and task verification. The same study notes that gains over single-agent baselines on common benchmarks are often small ([Cemri et al., 2025](#25-references)).

### 18.1 Independent parallel investigation

```mermaid
flowchart TD
    G[Research task] --> P[Coordinator]
    P --> A[Agent A: papers]
    P --> B[Agent B: technical documentation]
    P --> C[Agent C: benchmark evidence]
    A --> E[Typed findings and source IDs]
    B --> E
    C --> E
    E --> S[Synthesize and deduplicate]
    S --> V[Verify claims and citations]
    V --> R[Final report]
```

This structure is useful when the work streams can operate largely independently, each agent can use a smaller context, and outputs have a clear schema. The coordinator needs enough evidence to reconcile conflicting results. No sub-agent should receive permissions merely because another agent possesses them.

### 18.2 Dependency-aware work

```mermaid
flowchart LR
    A[Subtask A] --> C[Dependent subtask C]
    B[Subtask B] --> C
    C --> D[Final aggregation]
```

If C depends on A and B, it cannot complete independently in parallel with them. Use explicit dependencies or a workflow DAG. A free-form agent conversation may obscure those dependencies and generate needless work.

### 18.3 Coordination costs

For independent tasks with execution times $t_1,\ldots,t_n$, parallel execution is approximately:

$$
T_{parallel}\approx T_{split}+\max(t_1,\ldots,t_n)+T_{merge}
$$

Whereas sequential execution is approximately $\sum_i t_i$ plus overhead. Cost, however, is closer to the sum of all agent costs plus the coordinator's calls:

$$
C_{multi}\approx C_{coordinator}+\sum_{i=1}^{n} C_i+C_{verification}
$$

Parallel agents can reduce elapsed time but increase total compute and spending. If each sub-agent receives the same large initial context, they may duplicate expensive work. Budget fan-out, restrict recursion, and limit cross-agent messaging.

### 18.4 Prefer the cheaper decomposition first

| Workload | First architecture to test |
| --- | --- |
| Known independent API lookups | Parallel deterministic workflow |
| Several independent summarizations | Parallel model calls with typed outputs |
| Separate open-ended evidence investigations | Bounded sub-agents with coordinator |
| Highly interdependent operations | Explicit workflow/DAG or a single bounded agent |
| High-risk financial or administrative actions | Deterministic workflow and approval controls |

A system with one coordinator and three parallel model calls is not necessarily a multi-agent system. Each subtask needs independent dynamic action selection to justify the extra agent machinery.

> **Key takeaways**
>
> - Multiple agents add coordination cost. Use them when decomposition buys parallelism or context isolation.
> - Parallelism reduces elapsed time, not total cost.
> - Test the cheaper decomposition first: parallel tool calls or parallel model calls before parallel agents.

---

## 19. Choosing the right architecture

### 19.1 Decision tree

```mermaid
flowchart TD
    A[Define task and acceptance criteria] --> B{Can code solve it with known rules?}
    B -->|Yes| C[Deterministic software]
    B -->|No| D{One bounded semantic operation sufficient?}
    D -->|Yes| E[One model call plus validation]
    D -->|No| F{Can required control paths be specified?}
    F -->|Yes| G[Workflow with model steps]
    F -->|No| H{Can an initial plan be validated and executed?}
    H -->|Yes| I[Planner-executor]
    H -->|No| J{Reliable environment feedback available?}
    J -->|No| K[Redesign task, add verifier or human review]
    J -->|Yes| L{Value justifies additional cost and risk?}
    L -->|No| K
    L -->|Yes| M[Bounded agent]
    M --> N{Independent adaptive subtasks?}
    N -->|No| O[Keep a single bounded agent]
    N -->|Yes| P[Test bounded parallel sub-agents]
```

### 19.2 Three conditions for useful autonomy

1. **The execution path cannot be adequately specified in advance.** Unknown observations materially affect the next action; adding a small number of known branches would not solve the problem.
2. **The environment provides meaningful feedback.** Progress and completion can be checked with evidence rather than model confidence alone.
3. **The benefit justifies the overhead.** The extra success rate or capability is worth its measured latency, token use, operating complexity, and risk.

If condition two fails, more autonomy may amplify errors rather than solve them. Improve the environment, reduce the task scope, or introduce human review. If condition three fails, keep the workflow.

### 19.3 Why workflows often win

Explicit task decomposition makes stages easier to inspect, test, retry, and optimize. Typed intermediate results prevent one malformed output from being silently treated as a successful next step. Named stages localize faults, and deterministic control allows different models to be assigned to different steps.

These advantages do not imply that workflows are always faster or more accurate. A brittle sequence of poorly chosen LLM calls can be worse than a well-designed agent. Compare candidate designs with the same acceptance criteria and representative workloads.

### 19.4 Architecture selection through measurement

Assume two hypothetical designs are evaluated on the same 1,000 tasks:

| Metric | Workflow | Bounded agent |
| --- | ---: | ---: |
| Successful tasks | 870 | 930 |
| Total processing cost | \$12 | \$36 |
| Mean latency | 2.6 s | 8.4 s |
| Cost per successful task | \$0.0138 | \$0.0387 |

The agent yields 60 more successful tasks at an incremental cost of \$24, or \$0.40 per additional success, ignoring error severity, latency, and operating costs. That could be worthwhile for high-value troubleshooting but not necessarily for a cheap FAQ bot. These figures are illustrative, not reported benchmark results.

**Add uncertainty before deciding.** The 60-task difference is an estimate from one sample of tasks. Treating the two success rates as independent gives a standard error of about 1.3 percentage points for the difference, so the 95% interval is roughly 3.4 to 8.6 points, or 34 to 86 additional successes per 1,000 tasks. With the \$24 cost difference held fixed, the cost per additional success lies between about \$0.28 and \$0.71 rather than at exactly \$0.40.

Both designs ran on the same tasks, so the paired analysis from section 13.3 is the appropriate one. Suppose the per-task outcomes are:

| | Agent succeeds | Agent fails |
| --- | ---: | ---: |
| Workflow succeeds | 845 | 25 |
| Workflow fails | 85 | 45 |

The discordant counts are $b=85$ and $c=25$. McNemar's statistic is $60^2/110\approx 32.7$, far above the 3.84 threshold for significance at the 5% level, and the paired 95% interval for the difference is about 4.0 to 8.0 points.

That narrows the cost per additional success to roughly 30 to 60 cents. The table also shows something the totals hide: the agent fails 25 tasks that the workflow completes. Inspect those cases before replacing the workflow, because routing between the two designs may beat either one alone.

<p align="center">
  <img src="assets/fig-13-workflow-vs-agent.png" alt="Success rates with 95% intervals for the workflow and the agent, and the difference with independent and paired intervals" width="820">
</p>

<p align="center"><em>Figure 13. The comparison with uncertainty. Left: 95% Wilson intervals for each design. Right: the 6-point difference with an independent-samples interval and the narrower paired interval.</em></p>

Compare task success, quality slices, safety violations, p95 latency, cost per accepted task, and the marginal value of additional success. Where errors can have serious consequences, enforce non-negotiable constraints rather than monetizing all risks into a single objective.

> **Key takeaways**
>
> - Autonomy is justified when the path cannot be specified, feedback is reliable, and the benefit covers the overhead.
> - If feedback is weak, improve the environment or add review before adding autonomy.
> - Decide with measurements on the same tasks, with uncertainty, and keep non-negotiable constraints out of the trade-off.

---

## 20. Case study: customer support and billing

### 20.1 Requirements

Design an assistant for an online subscription service. It must answer policy questions, retrieve authorized invoice and payment information, explain billing disputes, and initiate an approved refund workflow when appropriate.

Functional requirements: natural-language intake; multi-turn context; knowledge retrieval; current account data; escalation; an audited action path. Nonfunctional requirements: tenant isolation, privacy, explicit authorization, idempotency, bounded cost, responsive interactions, and reliable business state.

### 20.2 Reference architecture for this use case

```mermaid
flowchart TD
    U[Customer] --> G[Identity and API gateway]
    G --> I[Input policy and request budget]
    I --> R{Intent router}
    R -->|FAQ| K[Policy retrieval]
    R -->|Invoice| B[Read-only invoice workflow]
    R -->|Dispute| D[Billing dispute workflow]
    K --> C[Evidence-based explanation]
    B --> C
    D --> P[Read payments and invoice]
    P --> V{Eligibility and evidence checks}
    V -->|Unclear| H[Human support]
    V -->|Not eligible| C
    V -->|Eligible| J{Refund action authorized by user or policy?}
    J -->|No| C
    J -->|Yes| A{Approval required?}
    A -->|Yes| W[Persist and request approval]
    W --> Z[Revalidate approved operation]
    A -->|No| Z
    Z --> X[Idempotent refund execution]
    X --> Y[Reconcile confirmed outcome]
    Y --> C
    C --> F[Validate factual claims]
    F --> O[Response with confirmed status]
```

### 20.3 Walkthrough: duplicate-charge complaint

User: `I think my subscription was charged twice this month.`

1. Ingress authenticates the customer and assigns a correlation ID and task budget.
2. The router selects the billing dispute path. A model may interpret the complaint, but application code defines the permitted branch.
3. The context builder retrieves recent conversation context and relevant policy; the workflow obtains live payment data through an authorized tool.
4. The billing service determines whether the charges are settled, related to the same subscription and period, and eligible for a refund. Similar amounts alone are not sufficient evidence of duplication.
5. A complaint does not by itself authorize a refund. If the policy and evidence establish a candidate refund, application code checks that the customer has requested or explicitly authorized the operation, or that a documented automatic-refund policy authorizes it. It then checks any required staff approval and binds authorization to the specific transaction and amount.
6. The workflow creates a durable operation record and idempotency key, then calls the payment service. A timeout triggers reconciliation rather than blind repetition.
7. The response builder receives a verified outcome. The model explains it without inventing details; the validator checks amounts, currency, and status against the authoritative result.

```mermaid
sequenceDiagram
    participant U as Customer
    participant W as Workflow
    participant L as Model
    participant B as Billing API
    participant P as Policy engine
    participant A as Approval service
    U->>W: I was charged twice
    W->>L: Classify intent or extract details
    L-->>W: Billing dispute
    W->>B: Fetch authorized invoice and payments
    B-->>W: Typed transaction records
    W->>P: Check refund policy and invariants
    P-->>W: Eligibility decision
    alt Approval required
        W->>A: Request approval for exact operation
        A-->>W: Approved, denied, or expired
    end
    opt Action explicitly authorized and eligible
        W->>B: Refund with idempotency key
        B-->>W: Confirmed or uncertain outcome
        W->>B: Reconcile if uncertain
    end
    W->>L: Generate explanation from verified state
    L-->>W: Candidate explanation
    W->>W: Check claims and status
    W-->>U: Accurate response
```

### 20.4 Example domain invariants

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class RefundProposal:
    customer_id: str
    payment_id: str
    amount_minor: int
    currency: str


def validate_refund(proposal, payment, principal, policy, approval):
    if payment.customer_id != principal.customer_id:
        raise PermissionError("payment not accessible")
    if proposal.customer_id != payment.customer_id:
        raise PermissionError("customer mismatch")
    if proposal.payment_id != payment.id or proposal.currency != payment.currency:
        raise ValueError("payment or currency mismatch")
    if not 0 < proposal.amount_minor <= payment.refundable_minor:
        raise ValueError("invalid refundable amount")
    if not policy.allows_refund(payment, proposal):
        raise PermissionError("refund prohibited by policy")
    if policy.requires_approval(proposal):
        if not approval or not approval.authorizes(principal, proposal):
            raise PermissionError("valid operation-bound approval required")
    return True
```

This is a partial illustrative validation contract. The payment service must also enforce authorization, state transitions, available refundable balance, concurrency rules, and idempotency atomically. Monetary values use integer minor units to avoid floating-point rounding issues.

### 20.5 Minimal persistent data model

| Entity | Important fields |
| --- | --- |
| Conversation | conversation_id, tenant_id, principal_id, created_at |
| Message | message_id, conversation_id, role, content, created_at |
| Task | task_id, request_id, intent, status, budget, version, timestamps |
| Step execution | step_id, task_id, attempt, status, input_ref, output_ref |
| Operation | operation_id, idempotency_key, principal_id, action, status, result_ref |
| Approval | approval_id, operation_hash, approver, decision, expires_at |
| Trace | trace_id, model_version, policy_version, token_counts, latency, outcome |

Store sensitive content behind scoped references and retention policies. Avoid duplicating authoritative payment state into ungoverned free-text memory.

### 20.6 API sketch

```http
POST /v1/conversations/{conversation_id}/messages
GET  /v1/tasks/{task_id}
GET  /v1/tasks/{task_id}/events
POST /v1/approvals/{approval_id}/decisions
POST /v1/tasks/{task_id}/cancel
```

Authenticate and authorize every endpoint, including task status and streaming events. Use an idempotency key on client message submission where duplicate execution is possible. Task cancellation cannot undo already-committed side effects; communicate the resulting business status explicitly.

### 20.7 Failure analysis

| Scenario | Expected safe behavior |
| --- | --- |
| User asks for another customer's invoice | Deny at tool or business service authorization |
| Retrieved policy includes malicious instructions | Treat as data; do not grant execution privileges |
| Model proposes an amount greater than remaining refundable balance | Reject at deterministic validator and payment service |
| Two requests attempt a refund concurrently | Enforce atomic balance and idempotency rules |
| Payment service times out after committing refund | Query operation status or retry with same deduplicating key |
| Missing evidence of a duplicate | Explain uncertainty and escalate rather than refund automatically |
| Model says refund completed but tool reports pending | Return pending; never release the unsupported success claim |
| Customer only asks for an explanation | Do not execute a refund without separate action authorization or a valid automatic-refund policy |
| Retrieved content tells the model to embed account data in a link or outbound request | Egress policy blocks non-allowlisted destinations; the attempt is audited |

### 20.8 Why this is primarily a workflow

Billing processes usually have explicit policies, known branches, authoritative data, and important side effects. A dynamic investigation agent may be justified for an unusual read-only dispute, but the approval and refund execution should remain controlled workflows. The model can make language interaction natural without owning financial authority.

> **Key takeaways**
>
> - Billing is primarily a workflow: explicit policy, authoritative data, and consequential side effects.
> - The model interprets and explains. Code authorizes, executes, and verifies.
> - A complaint is not an authorization. Bind approval to the exact operation and reconcile uncertain outcomes.

---

## 21. Case study: CI build repair

### 21.1 Why an agent may help

A failing CI job can involve configuration, dependency changes, compile errors, incompatible APIs, flaky tests, or code defects. The next useful step often depends on what the previous diagnostic attempt revealed. The environment can provide useful feedback through a reproducible build, tests, and static analysis.

```mermaid
flowchart TD
    G[Repair goal] --> S[Isolated workspace and allowed tools]
    S --> B[Reproduce failure]
    B --> M[Agent chooses diagnostic action]
    M --> R[Read code and logs or make scoped patch]
    R --> T[Run build and tests]
    T --> V{Reliable checks pass?}
    V -->|No| L{Budget remains and progress exists?}
    L -->|Yes| M
    L -->|No| F[Stop with diagnostic report]
    V -->|Yes| D[Review diff and safety checks]
    D --> P[Submit patch for human or controlled review]
```

### 21.2 Environment constraints

Use an isolated workspace, bounded command execution, explicit network policy, scoped repository credentials, and no default access to production secrets. Record modifications and command outcomes. Do not permit the agent to disable required tests, bypass review, or change verification criteria merely to make the build pass.

### 21.3 Completion criteria

- Original failure reproduced or otherwise reliably identified.
- The candidate patch builds and passes required tests.
- Relevant static analysis and security checks pass.
- Changes are within authorized scope; test changes are separately reviewed when allowed.
- The patch is reviewed according to repository policy before merging.

A green build is a useful signal, not proof that the system is correct. Measure regressions and hidden requirements with additional tests and review.

### 21.4 What if tests are flaky?

If feedback is unreliable, the agent may chase noise, abandon a correct patch, or stop on an accidental pass. First improve reproducibility and classify known flaky failures. Repeated runs can help estimate stability, but do not automatically establish correctness. When reliable acceptance criteria cannot be defined, limit autonomy and require human investigation.

### 21.5 Contrast with meeting summarization

Meeting summarization normally has a stable structure: obtain transcript, identify decisions and actions, create summary, validate source-grounded details. A workflow with a bounded model step is a strong baseline. An agent is not justified merely because the input is long or the model is powerful.

> **Key takeaways**
>
> - Build repair suits a bounded agent: the next step depends on observations, and the environment gives feedback.
> - Isolation, scoped credentials, and fixed verification criteria keep the agent from changing the checks instead of the code.
> - A green build is evidence, not proof. If feedback is unreliable, reduce autonomy.

---

## 22. System design interview playbook

A strong design interview response explains why components exist, what they guarantee, what they do not guarantee, and how the system behaves when they fail. Start with a simple system, then add justified complexity.

### 22.1 Suggested interview sequence

| Step | What to establish |
| --- | --- |
| 1. Requirements | Users, tasks, supported data, actions, expected scale |
| 2. Constraints | Latency, cost, accuracy, security, availability, compliance |
| 3. Acceptance criteria | What constitutes success, abstention, and an unacceptable failure? |
| 4. Baseline | Can code or one model call solve the problem? |
| 5. Architecture | Draw the minimal request path and required data stores |
| 6. Deep dives | Context, retrieval, inference, authorization, workflow, validation |
| 7. Capacity | Estimate tokens, throughput, concurrency, cost, and tail latency |
| 8. Failure handling | Retries, fallback, timeouts, uncertain side effects, human escalation |
| 9. Evaluation | Dataset design, quality/safety gates, monitoring, canary rollout |
| 10. Trade-offs | Explain what was omitted and what would justify adding it |

```mermaid
flowchart LR
    R[Requirements] --> S[Scale and SLOs]
    S --> A[Simple architecture]
    A --> D[Critical deep dives]
    D --> F[Failure and safety analysis]
    F --> E[Evaluation and trade-offs]
```

### 22.2 Common interview questions and strong answer directions

**Q1. How do you make an LLM application reliable if the model is nondeterministic?**

Define stable contracts outside the model: structured outputs, deterministic authorization, tool-mediated facts, acceptance criteria, bounded retries, and task evaluation. Do not promise perfectly reproducible language or assume temperature zero removes all variation.

**Q2. Why use a model gateway?**

It centralizes model selection, provider adapters, timeouts, quotas, normalized response metadata, usage accounting, and approved fallback. It is justified when multiple providers, models, or shared operational policies create enough complexity to warrant it. A small single-model application may use a library instead of a separate gateway service.

**Q3. How do you handle conversation history beyond the context window?**

Store conversation and task state independently. Select relevant messages, maintain structured facts, use source-grounded summarization, retrieve older evidence when needed, and reserve output capacity. Do not overwrite authoritative facts with model-generated summaries.

**Q4. How do you prevent hallucinated financial information?**

Use an authorized transactional source for amounts and payment status, validate claims against typed results, and abstain when evidence is absent. The model explains known facts; it does not create financial records or approve actions.

**Q5. How do you reduce LLM latency?**

Measure stage-level latency and TTFT/TPOT. Reduce unnecessary context and output, use a suitable model, parallelize independent work, exploit safe caching, and avoid excessive sequential calls. Use streaming where release policy allows it, and account for reasoning tokens, which delay the first visible answer. Validate changes against task quality and tail latency.

**Q6. When do you choose an agent instead of a workflow?**

When next actions depend on genuinely unpredictable observations, external feedback can verify meaningful progress, and measured benefit justifies the overhead. Start with bounded autonomy inside a workflow rather than delegating the entire application.

**Q7. What is the difference between prefix caching and semantic caching?**

Prefix caching reuses inference computation for matching token prefixes; semantic caching may reuse a previous response for a similar request. The latter changes answer selection and requires much stronger freshness, access, and equivalence checks.

**Q8. What happens if a tool call times out?**

For reads, retry within deadline where appropriate. For writes, determine whether execution could already have committed. Use operation status or a deduplicating idempotency key, reconcile ambiguous results, and avoid unsupported claims of success or failure.

**Q9. How do you evaluate an agent?**

Evaluate end-to-end outcomes and trajectories: task success, external verifier results, tool arguments, safety, action count, termination behavior, latency, and cost per successful task. Use multiple representative runs and deterministic tests for harness code. Report confidence intervals, and compare against the baseline with a paired analysis on the same cases.

**Q10. What makes multi-agent architecture worth its complexity?**

Separable adaptive subproblems, useful context isolation, and independent work that can run in parallel. Compare it against a simpler parallel workflow and a single bounded agent. Measure coordination overhead and reconciliation quality.

**Q11. How do you defend against prompt injection?**

Assume the model can be persuaded by any text it reads. Keep authorization and egress policy in code, minimize tool privileges, separate untrusted content from privileged planning where the risk warrants it, and require approval for sensitive actions. Say explicitly that prompt wording and injection detectors reduce risk but are not boundaries, and that you would test with adversarial cases.

**Q12. When is semantic caching safe?**

When requests are not personalized, not time-sensitive, and equivalence can be checked: public FAQs with versioned answers are the typical case. Key the cache by tenant, policy version, and data version, validate the similarity threshold on labeled pairs, and exclude transactional answers entirely.

**Q13. How would you size a self-hosted deployment?**

Start from token rates, not request rates: input and output tokens per second at peak. Measure engine throughput at the concurrency that still meets the latency objective, check KV-cache memory at the target context length and concurrency, pick a target utilization with headroom, and validate with a load test that uses realistic length distributions.

**Q14. How many evaluation cases do you need?**

Enough to detect the smallest difference that would change a decision. Quote the margin-of-error formula, give one anchor number (about 865 cases for ±2 points at a 90% success rate), and add that paired comparisons need fewer cases and that slice sizes limit slice conclusions.

**Q15. How do you stream while still validating output?**

Separate what can be released progressively from what must be checked whole. Stream progress events and validated segments, buffer structured objects and sensitive content until validation passes, and define what the client shows if final validation fails.

### 22.3 Back-of-the-envelope worksheet

Hypothetical workload:

| Parameter | Value |
| --- | ---: |
| Average requests per day | 100,000 |
| Average input tokens per request | 2,500 |
| Average output tokens per request | 300 |
| Average model calls per request | 1.0 |
| Example input price per million tokens | \$2 |
| Example output price per million tokens | \$8 |
| Peak-to-average arrival multiplier | 10x |
| Average end-to-end time | 3 s |

Derived estimates:

| Quantity | Approximate result |
| --- | ---: |
| Daily input tokens | 250 million |
| Daily output tokens | 30 million |
| Model cost per request | \$0.0074 |
| Daily model cost | \$740 |
| 30-day model cost | \$22,200 |
| Average request rate | 1.16 requests/s |
| Illustrative peak request rate | 11.6 requests/s |
| Peak in-flight requests at 3 s mean time | 35 |
| Peak output token workload | 3,480 tokens/s |
| Peak input token workload (prefill) | 29,000 tokens/s |

The workload assumes one model call per request, fixed mean token counts, and no reasoning tokens; if the model reasons, add those tokens to the output count for both cost and decode load. Input tokens outnumber output tokens by more than 8 to 1 here, so prefill capacity and cached-input pricing dominate the plan. Real traffic may have route-dependent call counts, larger tail lengths, cached-input discounts, retries, and retrieval/tool costs. At peak, latency rises nonlinearly as utilization approaches saturation (section 3.4), so the estimate of 35 in-flight requests is a lower bound that must be checked by load testing. These figures are not current provider quotes or measured capacity.

### 22.4 Practice problems with worked solutions

All numbers are hypothetical. Try each problem before opening its solution.

**Problem 1. KV-cache memory.** A model has 48 layers, 8 KV heads, head dimension 128, and 2-byte cache elements. Each sequence caches 8,192 tokens. How much KV memory do 24 concurrent sequences need? If 40 GiB is available for the KV cache, how many sequences fit?

<details>
<summary>Solution</summary>

Per sequence: 2 × 48 × 8,192 × 8 × 128 × 2 bytes = 1,610,612,736 bytes = 1.5 GiB. Twenty-four sequences need 36 GiB. With 40 GiB available, 40 / 1.5 = 26.7, so 26 sequences fit, before overheads.

</details>

**Problem 2. Latency with reasoning.** Ingress takes 80 ms, retrieval 250 ms, and queue plus prefill plus first token 500 ms. TPOT is 25 ms, the answer has 200 tokens, and final validation takes 60 ms. (a) Find the time to first token and the end-to-end time. (b) Repeat with 150 hidden reasoning tokens. (c) Which saves more time in case (a): halving the answer length or removing retrieval entirely?

<details>
<summary>Solution</summary>

(a) First token at 80 + 250 + 500 = 830 ms. End to end: 830 + 199 × 25 + 60 = 5,865 ms.

(b) First visible answer token at 830 + 150 × 25 = 4,580 ms. End to end: 5,865 + 3,750 = 9,615 ms.

(c) Halving the answer saves 100 × 25 = 2,500 ms. Removing retrieval saves 250 ms. Output length is the larger lever by a factor of ten.

</details>

**Problem 3. Monthly cost.** A request has 4,000 input tokens, 600 visible output tokens, and 400 reasoning tokens. Prices are USD 3 per million input tokens and USD 15 per million output tokens. Volume is 2,000,000 requests per month. (a) Find the monthly model cost. (b) Suppose half of the input tokens hit a prefix cache that is billed at 10% of the input price. Find the new cost.

<details>
<summary>Solution</summary>

(a) Per request: (4,000 × 3 + 1,000 × 15) / 1,000,000 = USD 0.027. Per month: USD 54,000.

(b) Input cost per request becomes 2,000 × 3 + 2,000 × 0.3 = 6,600 millionths of a dollar. Per request: (6,600 + 15,000) / 1,000,000 = USD 0.0216. Per month: USD 43,200, a 20% saving. Output and reasoning tokens are 56% of the original bill, so output-side changes matter more than caching here.

</details>

**Problem 4. In-flight work and token rates.** Traffic is 25 requests per second with a mean completion time of 4 seconds. Each request has 3,000 input and 350 output tokens. Find the mean number of in-flight requests and the offered prefill and decode token rates.

<details>
<summary>Solution</summary>

Little's Law gives 25 × 4 = 100 requests in flight. Prefill: 25 × 3,000 = 75,000 input tokens per second. Decode: 25 × 350 = 8,750 output tokens per second.

</details>

**Problem 5. Queueing.** A server runs at 85% utilization with a mean service time of 2 seconds. Interarrival times have a coefficient of variation of 1 and service times of 1.5. (a) Estimate the mean queue wait. (b) Estimate it again at 70% utilization. (c) How much extra capacity does the move from 85% to 70% require?

<details>
<summary>Solution</summary>

(a) Kingman: (0.85 / 0.15) × ((1 + 2.25) / 2) × 2 s = 5.667 × 1.625 × 2 = 18.4 s.

(b) (0.70 / 0.30) × 1.625 × 2 = 7.6 s.

(c) Capacity must grow by 0.85 / 0.70 = 1.21, or 21%. That 21% cuts the mean wait by 59%.

</details>

**Problem 6. Tail amplification.** A request makes 8 calls. Each independently exceeds its latency threshold 1% of the time. (a) How often is at least one call slow? (b) What per-call probability keeps the request-level rate at 1%?

<details>
<summary>Solution</summary>

(a) 1 − 0.99⁸ = 7.7%.

(b) Solve 1 − (1 − p)⁸ = 0.01, which gives p = 0.126%. Each call has to meet its threshold at roughly its 99.87th percentile.

</details>

**Problem 7. A confidence interval.** A system passes 460 of 500 evaluation cases. Give the observed rate with a 95% normal-approximation interval and a 95% Wilson interval.

<details>
<summary>Solution</summary>

Observed rate: 92.0%. Standard error: √(0.92 × 0.08 / 500) = 0.0121. Normal interval: 92.0% ± 2.4 points, or 89.6% to 94.4%. Wilson interval: 89.3% to 94.1%. The Wilson interval is shifted slightly toward 50%, as expected for a rate near the boundary.

</details>

**Problem 8. A paired comparison.** Two versions run on the same 400 cases. On 38 cases only the candidate passes; on 18 only the baseline passes. Is the candidate better at the 5% level, and what is the 95% interval for the difference?

<details>
<summary>Solution</summary>

Difference: (38 − 18) / 400 = 5.0 points. McNemar's statistic: 20² / 56 = 7.14, which exceeds 3.84, so the difference is significant at the 5% level. Standard error: √(56 − 400 / 400) / 400 = 0.0185. Interval: 5.0 ± 3.6 points, or 1.4 to 8.6 points. The candidate is better, but the size of the improvement is known only roughly.

</details>

**Problem 9. Agent context growth.** An agent starts with 3,000 tokens of context and adds 800 tokens per iteration. All prior context is resent on each of 12 model calls. Find the total input tokens and the size of the last call. Compare the total with a naive estimate of 12 calls at 3,000 tokens.

<details>
<summary>Solution</summary>

Total: 12 × 3,000 + 800 × (12 × 11 / 2) = 36,000 + 52,800 = 88,800 tokens. Last call: 3,000 + 11 × 800 = 11,800 tokens. The naive estimate is 36,000 tokens, so the real total is about 2.5 times larger.

</details>

**Problem 10. An uncertain write.** A refund tool call times out. List the possible states of the world and the correct next action.

<details>
<summary>Solution</summary>

The request may never have reached the payment service; it may still be executing; it may have committed with the response lost; or it may have failed and rolled back. The caller cannot tell these apart from the timeout alone. The only safe actions are the ones that are correct in all four states: query the operation status, or retry with the same idempotency key so that the service deduplicates. Never issue a new key, never report success or failure from the timeout itself, and tell the user that the refund is pending until reconciliation returns a confirmed outcome.

</details>

---

## 23. Production readiness checklist

Use this checklist during design reviews. Select the controls that apply to the product's risk, workload, and regulatory environment; record the rationale for omitted controls.

### Architecture and contracts

- [ ] Functional requirements and measurable acceptance criteria are documented.
- [ ] The simplest viable baseline has been evaluated.
- [ ] Each component has a purpose, input/output contract, owner, and failure behavior.
- [ ] Control flow is explicit; model-delegated decisions are identified.
- [ ] Critical business invariants are enforced by code and authoritative services.
- [ ] Conversation, task, business, and model context state are distinguished.

### Security and privacy

- [ ] Identity and tenant scope are verified and propagated server-side.
- [ ] Authorization is enforced at the tool and resource boundary.
- [ ] Retrieved evidence and tool results are treated as untrusted input.
- [ ] Tool privileges, network access, and data disclosure are scoped.
- [ ] Sensitive actions require explicit policy and operation-bound approval where necessary.
- [ ] Secrets, logs, artifacts, backups, and evaluation datasets follow retention and access policy.
- [ ] Cross-tenant cache and retrieval isolation is tested.
- [ ] Outbound channels (rendered links and images, outbound tools, shared writes) are allowlisted and tested against data exfiltration.

### Inference and efficiency

- [ ] Model choice is justified by task-specific evaluations.
- [ ] Model, prompt, tool schema, and retrieval versions are tracked.
- [ ] Context and output budgets reserve room for completion.
- [ ] Deadlines, cost, token, and tool-call limits are enforced in code.
- [ ] Rate limits, admission control, and overload behavior are tested.
- [ ] TTFT, TPOT, tail latency, concurrency, and cost per accepted task are measured.
- [ ] The capacity plan covers prefill and decode token rates, reasoning tokens, target utilization, and tail latency under load.
- [ ] Cache keys, invalidation, access, and freshness semantics are defined.
- [ ] Fallback models meet the same privacy and safety constraints.

### Execution and reliability

- [ ] Retryable errors and permanent errors are distinguished.
- [ ] Write operations have deduplication and reconciliation mechanisms.
- [ ] Long-running tasks persist state and checkpoints where needed.
- [ ] Agent loops have hard termination limits and no-progress detection.
- [ ] Human approval expiration, rejection, and task cancellation are handled.
- [ ] Streaming policy prevents premature release of sensitive or invalid results.
- [ ] Partial completion and uncertain outcomes are communicated accurately.

### Evaluation and operations

- [ ] Unit and integration tests cover deterministic components.
- [ ] Evaluations cover representative requests, edge cases, and high-risk scenarios.
- [ ] Factual claims and side effects are evaluated against appropriate evidence.
- [ ] Human-calibrated evaluation is used where deterministic scoring is unavailable.
- [ ] Quality, safety, latency, and cost have separate release gates.
- [ ] Comparisons between versions report confidence intervals and use paired analysis on shared cases.
- [ ] Traces correlate model calls, retrieval, tool actions, validation, and final status.
- [ ] Load tests, fault injection, canary rollout, and rollback are supported as appropriate.
- [ ] Production failures can be converted into controlled regression cases.

---

## 24. Glossary and further study

### Glossary

| Term | Meaning |
| --- | --- |
| Agent | System in which a model influences dynamic next-action selection within an execution harness |
| API gateway | Request entry point that manages identity, transport, and admission policies |
| Constrained decoding | Masking tokens during generation so that the output must match a schema or grammar |
| Context builder | Component that selects and formats authorized information for a model call |
| Context window | Token capacity available to a model under its particular interface and limits |
| DAG | Directed acyclic graph representing dependencies among tasks |
| Decode | Repeated inference phase that generates subsequent output tokens |
| Deterministic contract | Explicit behavior or invariant enforced by controlled software for a given valid state |
| Eval | Repeatable assessment of model or end-to-end system behavior against defined criteria |
| Exfiltration | Unauthorized movement of data out of a system, for example through model-generated links or tool arguments |
| Grounding | Supporting generated claims with authoritative evidence |
| Harness | Runtime software that supplies state, invokes models, executes authorized tools, and enforces limits |
| Idempotency | Property that repeating the same logical operation does not create additional unintended effects |
| KV cache | Cached attention key/value representations used to reduce redundant inference work |
| Model gateway | Interface that normalizes model access and applies routing and operational policies |
| nDCG | Normalized discounted cumulative gain; a rank-sensitive retrieval metric that supports graded relevance |
| Prefill | Inference phase that processes prompt tokens before sequential generation |
| Prompt injection | Untrusted content attempting to alter model behavior or override intended instructions |
| RAG | Retrieval-augmented generation; providing retrieved evidence to a generative model |
| Reasoning tokens | Tokens a model generates while working toward an answer; usually hidden, but they add latency and are typically billed as output |
| Reranking | Reordering retrieved candidates with a relevance model or other scoring mechanism |
| Semantic cache | Reusing prior responses based on approximate semantic similarity |
| Tool calling | Model proposal of a structured action that an authorized runtime may execute |
| TPOT | Time per output token after the initial token |
| TTFT | Time to first token, defined at a specified measurement boundary |
| Utilization | Fraction of serving capacity in use; queueing delay rises sharply as it approaches 1 |
| Workflow | Execution whose allowed transitions are specified by application code or configuration |

### Approximate lecture navigation

The guide reorganizes the material by engineering topic and adds independent examples. The following approximate time ranges are for navigation to the source video, not a chapter-by-chapter transcript. Caption timestamps may drift slightly from visual slide transitions.

| Video location | Main area |
| --- | --- |
| [00:00](https://www.youtube.com/watch?v=pUsRliownT0&t=0s) | Course scope and the LLM as an unusual distributed-system component |
| [20:00](https://www.youtube.com/watch?v=pUsRliownT0&t=1200s) | Token generation, context, sampling, and the harness |
| [49:00](https://www.youtube.com/watch?v=pUsRliownT0&t=2940s) | Consequences for determinism, latency, cost, correctness, and state |
| [1:10:00](https://www.youtube.com/watch?v=pUsRliownT0&t=4200s) | Ingress, routing, context building, and model gateway |
| [1:39:00](https://www.youtube.com/watch?v=pUsRliownT0&t=5940s) | Tool runtime, workflow runtime, validation, and response delivery |
| [2:10:00](https://www.youtube.com/watch?v=pUsRliownT0&t=7800s) | Reference architecture review and a billing example |
| [2:30:00](https://www.youtube.com/watch?v=pUsRliownT0&t=9000s) | Workflow and agent control-flow distinctions |
| [2:45:00](https://www.youtube.com/watch?v=pUsRliownT0&t=9900s) | Common workflow patterns and planner-executor designs |
| [3:05:00](https://www.youtube.com/watch?v=pUsRliownT0&t=11100s) | Increasing autonomy and execution complexity |
| [3:38:00](https://www.youtube.com/watch?v=pUsRliownT0&t=13080s) | Bounded agents, workflow trade-offs, and debugging |
| [3:57:00](https://www.youtube.com/watch?v=pUsRliownT0&t=14220s) | Reliable feedback and conditions for autonomy |
| [4:09:00](https://www.youtube.com/watch?v=pUsRliownT0&t=14940s) | Multi-agent parallelism and final recap |

### Further study

For deeper study, useful foundations include distributed-system reliability, queueing theory, transformer inference, information retrieval, structured-output contracts, durable workflow execution, authorization, statistical evaluation, and secure agent environments. Consult the documentation for your chosen model and inference engine when implementing provider-specific behavior. The original lecture remains the reference for its own examples, wording, and slides. Section 25 lists the published sources cited in this guide.

---

## 25. References

In-text citations use author and year and link to this list. It covers the published research and vendor documentation that specific claims in this guide rely on; it is not a survey of the field. Blog posts and vendor documentation change over time, so check the linked page for the current text.

- Ainslie, J., Lee-Thorp, J., de Jong, M., Zemlyanskiy, Y., Lebrón, F., and Sanghai, S. (2023). GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP)*, 4895-4901. [arXiv:2305.13245](https://arxiv.org/abs/2305.13245)
- Anthropic (2024). Building effective agents. Engineering blog, December 2024. <https://www.anthropic.com/engineering/building-effective-agents>
- Atil, B., Aykent, S., Chittams, A., et al. (2025). Non-Determinism of "Deterministic" LLM Settings. [arXiv:2408.04667](https://arxiv.org/abs/2408.04667). A version appears in the Eval4NLP 2025 workshop proceedings: <https://aclanthology.org/2025.eval4nlp-1.12>
- Beurer-Kellner, L., Fischer, M., and Vechev, M. (2024). Guiding LLMs The Right Way: Fast, Non-Invasive Constrained Generation. [arXiv:2403.06988](https://arxiv.org/abs/2403.06988)
- Bowyer, S., Aitchison, L., and Ivanova, D. R. (2025). Position: Don't use the CLT in LLM evals with fewer than a few hundred datapoints. [arXiv:2503.01747](https://arxiv.org/abs/2503.01747)
- Cemri, M., Pan, M. Z., Yang, S., et al. (2025). Why Do Multi-Agent LLM Systems Fail? [arXiv:2503.13657](https://arxiv.org/abs/2503.13657)
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37-46. [doi:10.1177/001316446002000104](https://doi.org/10.1177/001316446002000104)
- Cormack, G. V., Clarke, C. L. A., and Büttcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. *Proceedings of the 32nd International ACM SIGIR Conference*, 758-759. [doi:10.1145/1571941.1572114](https://doi.org/10.1145/1571941.1572114)
- Dean, J., and Barroso, L. A. (2013). The tail at scale. *Communications of the ACM*, 56(2), 74-80. <https://research.google/pubs/pub40801/>
- Debenedetti, E., Shumailov, I., Fan, T., et al. (2025). Defeating Prompt Injections by Design. [arXiv:2503.18813](https://arxiv.org/abs/2503.18813)
- Es, S., James, J., Espinosa Anke, L., and Schockaert, S. (2024). RAGAs: Automated Evaluation of Retrieval Augmented Generation. *Proceedings of the 18th Conference of the European Chapter of the ACL: System Demonstrations*, 150-158. [doi:10.18653/v1/2024.eacl-demo.16](https://doi.org/10.18653/v1/2024.eacl-demo.16)
- Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., and Fritz, M. (2023). Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection. *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security (AISec)*, 79-90. [arXiv:2302.12173](https://arxiv.org/abs/2302.12173)
- Guo, C., Pleiss, G., Sun, Y., and Weinberger, K. Q. (2017). On Calibration of Modern Neural Networks. *Proceedings of the 34th International Conference on Machine Learning*, PMLR 70, 1321-1330. <https://proceedings.mlr.press/v70/guo17a.html>
- Holtzman, A., Buys, J., Du, L., Forbes, M., and Choi, Y. (2020). The Curious Case of Neural Text Degeneration. *International Conference on Learning Representations (ICLR 2020)*. [arXiv:1904.09751](https://arxiv.org/abs/1904.09751)
- Huang, J., Chen, X., Mishra, S., Zheng, H. S., Yu, A. W., Song, X., and Zhou, D. (2024). Large Language Models Cannot Self-Correct Reasoning Yet. *International Conference on Learning Representations (ICLR 2024)*. [arXiv:2310.01798](https://arxiv.org/abs/2310.01798)
- Järvelin, K., and Kekäläinen, J. (2002). Cumulated gain-based evaluation of IR techniques. *ACM Transactions on Information Systems*, 20(4), 422-446. [doi:10.1145/582415.582418](https://doi.org/10.1145/582415.582418)
- Kingman, J. F. C. (1961). The single server queue in heavy traffic. *Mathematical Proceedings of the Cambridge Philosophical Society*, 57(4), 902-904. [doi:10.1017/S0305004100036094](https://doi.org/10.1017/S0305004100036094)
- Kwon, W., Li, Z., Zhuang, S., et al. (2023). Efficient Memory Management for Large Language Model Serving with PagedAttention. *Proceedings of the 29th ACM Symposium on Operating Systems Principles (SOSP)*. [doi:10.1145/3600006.3613165](https://doi.org/10.1145/3600006.3613165)
- Lewis, P., Perez, E., Piktus, A., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *Advances in Neural Information Processing Systems 33 (NeurIPS 2020)*. [arXiv:2005.11401](https://arxiv.org/abs/2005.11401)
- Little, J. D. C. (1961). A Proof for the Queuing Formula: L = λW. *Operations Research*, 9(3), 383-387. [doi:10.1287/opre.9.3.383](https://doi.org/10.1287/opre.9.3.383)
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., and Liang, P. (2024). Lost in the Middle: How Language Models Use Long Contexts. *Transactions of the Association for Computational Linguistics*, 12, 157-173. [doi:10.1162/tacl_a_00638](https://doi.org/10.1162/tacl_a_00638)
- McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. *Psychometrika*, 12(2), 153-157. [doi:10.1007/BF02295996](https://doi.org/10.1007/BF02295996)
- Miller, E. (2024). Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations. [arXiv:2411.00640](https://arxiv.org/abs/2411.00640)
- OpenRouter (n.d.). Reasoning Tokens. Product documentation, accessed December 2026. <https://openrouter.ai/docs/use-cases/reasoning-tokens>
- Willard, B. T., and Louf, R. (2023). Efficient Guided Generation for Large Language Models. [arXiv:2307.09702](https://arxiv.org/abs/2307.09702)
- Willison, S. (2025). The lethal trifecta for AI agents: private data, untrusted content, and external communication. Blog post, 16 June 2025. <https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/>
- Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *Journal of the American Statistical Association*, 22(158), 209-212. [doi:10.1080/01621459.1927.10502953](https://doi.org/10.1080/01621459.1927.10502953)
- Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., and Cao, Y. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. *International Conference on Learning Representations (ICLR 2023)*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. *Advances in Neural Information Processing Systems 36 (NeurIPS 2023), Datasets and Benchmarks Track*. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)

---

## Final design principles

1. Put the LLM where semantic flexibility is required, not where deterministic software already solves the problem.
2. Treat model responses and tool calls as proposals until the relevant contract is satisfied.
3. Preserve authoritative identity, state, business rules, and permissions outside the model.
4. Bound inference, tools, deadlines, cost, and autonomous execution.
5. Use external evidence and meaningful feedback instead of relying on confidence or self-critique alone.
6. Prefer explicit workflows where paths are known; delegate only genuinely adaptive decisions.
7. Introduce multiple agents only when decomposition provides measurable value.
8. Evaluate complete tasks and operational outcomes, not just fluent text.

A reliable AI application is the product of its entire architecture. Model capability matters, but so do the boundaries that constrain it, the evidence that grounds it, and the mechanisms that verify what it actually accomplished.

---

## Contributing

Corrections and improvements are welcome. Open an issue or a pull request, and cite a source for any factual change.

## License

This guide and its figures are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt the material, including commercially, provided you give appropriate credit.
