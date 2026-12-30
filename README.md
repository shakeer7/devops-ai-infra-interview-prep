# DevOps and AI infrastructure interview prep

Dec 30, 2026

## How to use this

Senior rounds test trade-offs and failure modes, not definitions. Answer in this order: the constraint, your choice, what it costs, how you would measure it.

Your edge is operations. Say plainly where you have production experience and where you have only studied or labbed something. Interviewers dig until a bluff breaks.

Learn these formulas first. The figures in the examples are illustrative.

| Quantity | Formula | Worked example |
| --- | --- | --- |
| Weight memory | parameters × bytes per parameter | 70B at FP16 = 140 GB; at 4-bit about 35 GB |
| KV cache per token | 2 × layers × KV heads × head size × bytes | 32 × 8 × 128 at FP16 = 128 KiB |
| Request latency | TTFT + (output tokens - 1) × time per token | 0.5 s + 499 × 20 ms = about 10.5 s |
| Concurrency (Little’s law) | arrival rate × latency | 10 requests/s × 10 s = 100 in flight |
| Cost per 1M tokens | GPU price per hour ÷ (tokens/s × 3600) × 1,000,000 | $2 per hour at 2,000 tokens/s = $0.28 |

## Inference engines

### 1. GPU memory, quantization and batching

**Definition:** VRAM is the GPU’s own memory. Quantization stores numbers with fewer bits. Batching processes several requests together.

**Analogy:** A small desk (VRAM). You shrink your books to pocket editions (quantization) and answer several students from one open page (batching).

**Q:** A 70B model must serve on two 80 GB GPUs. FP16 does not fit well. What do you do?

**A:** FP16 weights need 140 GB of 160 GB, which leaves too little for KV cache and activations. I would test 8-bit (about 70 GB) before 4-bit (about 35 GB). I compare quality on our own eval set, then throughput and latency at real concurrency. Lower precision saves memory, but speed depends on kernel support for that format and GPU.

**Follow-up:** Why does batch size raise throughput? Decoding is usually limited by memory bandwidth, so one read of the weights can serve many sequences. The price is KV memory and slower time per token.

### 2. vLLM, SGLang and TensorRT-LLM

**Definition:** Inference engines are software that runs a trained model and serves many requests efficiently.

**Analogy:** Three kitchen systems cooking the same recipe. One is versatile, one reuses prepared bases well, one is tuned for a particular stove.

**Q:** Which engine would you choose, and why?

**A:** I start with vLLM for broad model and hardware support. I benchmark SGLang when prompts share long prefixes or output is structured. I consider TensorRT-LLM when we are all NVIDIA and can spend tuning effort for peak performance. I decide on our traffic shape, not public benchmarks, and pin versions because rankings move between releases.

**Follow-up:** What do you hold constant in the test? Model, precision, GPUs, input and output length distributions, arrival rate and latency target.

### 3. KV cache, prefix caching and speculative decoding

**Definition:** A KV cache stores attention data for tokens already processed. Prefix caching shares it between requests with the same start. Speculative decoding lets a small drafter guess tokens that the large model checks.

**Analogy:** KV cache is your notes, so you do not reread the book. Prefix caching is sharing chapter one notes. Speculative decoding is a junior drafting and a senior approving.

**Q:** Size the KV cache for 100 concurrent 4,096-token sequences on the 128 KiB per token model above.

**A:** 409,600 tokens × 128 KiB = 50 GiB, before weights. That is why admission control and paged KV allocation matter. Prefix caching reuses blocks for identical leading tokens, so put stable content first and variable content last.

**Follow-up:** When does speculative decoding help? A cheap drafter proposes k tokens and the main model verifies them in one pass. With acceptance p, expected tokens per step are (1 - p^(k+1)) / (1 - p): 3.36 for p = 0.8 and k = 4. It can hurt at high load or low acceptance.

### 4. Disaggregated prefill and decode

**Definition:** Prefill reads the whole prompt. Decode writes the answer one token at a time. Disaggregation runs them on separate GPUs.

**Analogy:** In a restaurant, one cook does all the chopping and another plates dish by dish, so a big chopping job does not stop service.

**Q:** Why put prefill and decode on separate GPUs?

**A:** Prefill is mostly compute-bound and decode is mostly bandwidth-bound. Sharing a GPU lets long prompts stall token generation. Separate pools scale and tune independently. The cost is moving KV cache over a fast link, more moving parts and possible idle capacity in one pool. I would try chunked prefill first and split only when tail latency still misses target. [NVIDIA Dynamo](https://docs.nvidia.com/dynamo/dev/knowledge-base/modular-components/backends/disaggregation) is one orchestration option.

**Follow-up:** Decode workers sit idle while prefill queues. What now? Rebalance the pool ratio, then check transfer time and routing.

```mermaid
flowchart LR
  R[Router] --> P[Prefill GPUs] -->|KV cache| D[Decode GPUs] --> U[User]
```

### 5. Continuous batching and token throughput

**Definition:** Continuous batching adds and removes requests at every generation step. Throughput is tokens produced per second.

**Analogy:** A shared auto picks up a new rider as soon as a seat frees, instead of waiting for everyone to get down.

**Q:** Throughput is high but users say it feels slow. Explain.

**A:** Continuous batching admits and retires requests at each decode step, so finished sequences free slots at once. Total tokens per second can rise while each user’s time per token worsens. I report TTFT and time per token at p50, p95 and p99, plus goodput: requests that met the target.

**Follow-up:** Which knobs? Maximum running sequences, maximum tokens per batch, chunked prefill size and KV memory share. Watch preemptions.

## Training and model artifacts

### 6. DDP, FSDP and DeepSpeed

**Definition:** Distributed training splits work across GPUs. DDP copies the model to each. FSDP and DeepSpeed ZeRO split the model state among them.

**Analogy:** DDP gives every student the full textbook and different exercises. FSDP gives each a few chapters, which they swap when needed.

**Q:** When is DDP not enough?

**A:** DDP keeps a full copy of model, gradients and optimizer on every GPU, so it fails when that state exceeds one GPU. FSDP shards it across GPUs and gathers weights as needed. DeepSpeed ZeRO does the same in stages: optimizer state, then gradients, then parameters. Each step saves memory and adds communication.

**Follow-up:** And if one layer’s activations are too big? Add activation checkpointing, or tensor or pipeline parallelism.

### 20. LoRA and QLoRA

**Definition:** LoRA trains small add-on matrices while the base model stays frozen. QLoRA does it over a 4-bit base.

**Analogy:** Sticky notes on a printed textbook instead of reprinting it. QLoRA uses a compressed photocopy of the book.

**Q:** Explain LoRA and when you would not fine-tune.

**A:** LoRA freezes the base weights and learns two small matrices of rank r. For a 4096 × 4096 layer at r = 16, that is 131,072 parameters instead of about 16.8 million. QLoRA also loads the frozen base in 4-bit to save memory. I would not fine-tune to add fast-changing facts. Retrieval does that better.

**Follow-up:** How do you serve many adapters? Share one base model and load adapters per request, then watch cache misses and isolation between tenants.

### 21. Multi-node training, NCCL and InfiniBand

**Definition:** NCCL is NVIDIA’s library for GPU-to-GPU communication. InfiniBand is a fast, low-latency network.

**Analogy:** NCCL is the courier company and InfiniBand is the expressway. A courier stuck on village roads (plain TCP) delays everyone.

**Q:** Going from one node to four gives only 1.8 times the throughput. Debug it.

**A:** I split step time into data loading, compute and communication. Then I run an NCCL all-reduce benchmark between nodes and compare with the expected link speed. I check that NCCL picked InfiniBand or RoCE and not TCP, using NCCL\_DEBUG=INFO. Then GPU to NIC topology, GPUDirect RDMA and one slow node holding back the rest.

**Follow-up:** A job hangs with no error. Likely one rank died or diverged in its collective calls. Check per-rank logs, set timeouts and capture stack dumps.

### 22. Checkpointing and recovery

**Definition:** A checkpoint is a saved snapshot of training state that lets a job resume after failure.

**Analogy:** A save point in a game. Save too rarely and you lose hours. Save constantly and you barely play.

**Q:** How often should you checkpoint?

**A:** The Young/Daly estimate is the square root of 2 × checkpoint cost × mean time between failures. With a 5 minute write and 24 hour MTBF, that is 120 minutes. Save optimizer, scheduler, step, random state and data loader position, not only weights. Write sharded and asynchronously, publish atomically and keep several versions.

**Follow-up:** How do you know recovery works? Kill a node on purpose and resume. An untested checkpoint is a hope.

### 23. safetensors, ONNX and GGUF

**Definition:** File formats for trained models: safetensors holds weights safely, ONNX holds a portable computation graph, GGUF packages weights and metadata for llama.cpp.

**Analogy:** safetensors is a sealed box of parts, ONNX is a universal assembly drawing, GGUF is a compact travel kit.

**Q:** Which format do you ship?

**A:** safetensors for weights in GPU serving, because loading it does not execute code as unsafe pickle files can. GGUF for llama.cpp style CPU or edge use, with quantization and metadata in the file. ONNX when I need a portable computation graph across runtimes. Every conversion gets an output comparison against the source.

**Follow-up:** Is safetensors enough for trust? No. Verify source and hash, and review any custom model code.

## Serving, Kubernetes and GPU scheduling

### 7. Model serving and autoscaling

**Definition:** Model serving exposes a model as an API. Autoscaling changes the number of replicas with demand.

**Analogy:** A bank opens more counters when the queue grows, but each new clerk needs time to set up.

**Q:** Why is CPU-based autoscaling wrong for LLM serving, and what replaces it?

**A:** CPU barely reflects GPU saturation. I scale on waiting requests, KV cache usage and TTFT, using KEDA or custom metrics. New replicas take minutes to pull images and load weights, so I keep warm capacity, cache weights locally and scale down slowly.

**Follow-up:** Scale to zero? Only where a cold start of minutes is acceptable.

### 8. Kubernetes for GPU workloads

**Definition:** Kubernetes places containers on machines. GPU workloads need drivers and a plugin or DRA so it can see and assign GPUs.

**Analogy:** A hotel front desk can only allot a special suite if the suite is listed in its register.

**Q:** A GPU pod is stuck in Pending. Walk me through it.

**A:** Read the scheduler events. Check that the node advertises GPU resources, which depends on the driver and device plugin, often managed by the GPU Operator. Then taints and tolerations, node selectors, quotas and fragmentation. Finally, check whether the autoscaler can add that GPU node type within cloud quota.

**Follow-up:** Device plugin or Dynamic Resource Allocation? The plugin exposes whole devices or fixed slices as counts. DRA lets workloads claim devices by attributes. Check that your cluster version and drivers support it.

### 9. GPU scheduling and utilization

**Definition:** GPU scheduling decides which job gets which GPU and when. Utilization is how much of that capacity does useful work.

**Analogy:** Booking meeting rooms. A room booked but empty is wasted, and a team of eight cannot start with four chairs.

**Q:** The cluster shows 30% utilization while teams wait for GPUs. Fix it.

**A:** First find allocated but idle GPUs. Then add queues with quotas, borrowing and preemption, for example with Kueue. Use gang scheduling so multi-node jobs do not hold half their GPUs. Use MIG where isolation matters and time-slicing only for trusted, bursty work. Time-slicing gives no memory isolation.

**Follow-up:** Why is nvidia-smi utilization misleading? It shows that some kernel was running, not how much of the chip was busy. Add DCGM profiling metrics and tokens per GPU.

### 24. Streaming and time to first token

**Definition:** Streaming sends tokens as they are generated. TTFT is the wait until the first one arrives.

**Analogy:** A waiter who brings the starter quickly instead of holding everything until the full meal is ready.

**Q:** TTFT is 4 s. Where do you look?

**A:** Trace each stage: gateway, auth, retrieval, reranking, queue wait and prefill. Common fixes are shorter prompts, prefix caching, chunked prefill and more capacity. Stream over server-sent events and confirm no proxy buffers the response.

**Follow-up:** The client disconnects mid-stream. Propagate the cancellation to the engine, or you pay for tokens nobody reads.

### 28. Load testing inference endpoints

**Definition:** Load testing sends controlled traffic to find where latency and errors break your targets.

**Analogy:** A fire drill with a real crowd of mixed speeds, not ten identical people walking politely.

**Q:** How is load testing an LLM different from testing a REST API?

**A:** Requests vary hugely in cost, so I replay realistic input and output lengths and prefix reuse. I use open-loop arrivals, because closed-loop clients slow down when the server does and hide the queue. I ramp until TTFT or time per token breaks the target, then run a soak test.

**Follow-up:** What invalidates results? Identical prompts hitting cache, a saturated load generator or a cold server.

## Retrieval, agents and tools

### 10. Vector databases and retrieval pipelines

**Definition:** A vector database stores embeddings, numeric forms of meaning, and finds the nearest ones. A retrieval pipeline prepares data and fetches it.

**Analogy:** A library that shelves books by topic similarity, so related books sit together even with different titles.

**Q:** HNSW or IVF?

**A:** HNSW gives high recall and low latency but uses much memory. IVF, especially with product quantization, is smaller and cheaper but needs training and probe tuning. I measure recall against exact search. For many corpora, hybrid keyword plus vector search matters more than the index.

**Follow-up:** You change the embedding model. Re-embed into a new index, compare, then switch. Never mix vectors from two models.

### 11. RAG evaluation and reranking

**Definition:** RAG retrieves documents and gives them to the model to answer from. Reranking reorders retrieved results by relevance.

**Analogy:** An open-book exam. Retrieval pulls a stack of pages, reranking puts the most useful on top.

**Q:** Answers are wrong. Is it retrieval or generation?

**A:** I score them apart. Retrieval: recall@k, MRR or nDCG on labeled questions. Generation: faithfulness to the context and answer correctness. A cross-encoder reranker reorders, say, the top 50 down to 5. It improves precision but adds latency and cannot recover a document never retrieved.

**Follow-up:** No labels? Build a small set from real queries and have a domain expert check it.

```mermaid
flowchart LR
  Doc[Documents] --> E[Chunk and embed] --> V[(Vector database)]
  Q[Question] --> Rt[Retrieve top 50]
  V --> Rt --> Rr[Rerank to 5] --> A[Model answers]
```

### 17. MCP servers and tool calling

**Definition:** MCP is an open protocol that connects AI applications to tools and data. Tool calling is the model requesting an action that your code runs.

**Analogy:** USB-C for AI tools: one plug shape, many devices. You still decide which devices to trust.

**Q:** How would you run MCP servers in production?

**A:** The [2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28/changelog) removed protocol-level sessions from Streamable HTTP, so servers can sit behind an ordinary load balancer. I put them behind a gateway with OAuth, per-tool authorization, schema validation, timeouts and audit logs. Write actions need idempotency and, when risky, human approval.

**Follow-up:** A stream breaks mid-call. That revision removed stream resumption, so the client issues a new request. Side-effecting tools must tolerate the repeat.

### 18. Agent workflows and long-running tasks

**Definition:** An agent workflow lets a model choose and run steps toward a goal. Long-running tasks must survive restarts.

**Analogy:** A courier with a delivery log. If the bike breaks down, the next rider continues and does not deliver the same parcel twice.

**Q:** An agent task takes 40 minutes and the pod restarts at minute 30. What happens?

**A:** It should resume. I persist each step and result in a durable workflow engine or queue, such as Temporal. Completed side effects are not repeated because each carries an idempotency key. I set step, time and spend limits, and offer cancel.

**Follow-up:** When not to use an agent? When the steps are known. A fixed workflow is cheaper and easier to test.

### 29. Context management and agent memory

**Definition:** Context is what the model can see in one request. Memory is information stored outside it and fetched later.

**Analogy:** Context is your whiteboard and memory is the filing cabinet. When the board fills, you keep a summary and file the rest.

**Q:** The conversation exceeds the context window. What do you do?

**A:** Treat context as a budget: instructions, tools, retrieved data, recent turns and reserved output. Summarize old turns, keep exact identifiers and decisions in structured state, and fetch long-term memory only when relevant. Memory needs tenant scoping, expiry, deletion and protection from poisoned writes.

**Follow-up:** How do you test compaction? Replay long sessions and check that key facts survive.

## Gateways, cost and observability

### 12. Prompt caching and cost optimization

**Definition:** Prompt caching reuses computation for a repeated prompt start. Cost optimization lowers spend per successful result.

**Analogy:** A tiffin centre makes the batter once in the morning and cooks each dosa to order.

**Q:** Cut the inference bill by 40% without hurting quality. Plan?

**A:** Measure cost per successful task by feature first. Then stabilize prompt prefixes for caching, trim context, cap output, route easy requests to smaller models and batch offline work. Each change must pass evals. Do not promise 40% before measuring where the money goes.

**Follow-up:** Prompt cache or semantic cache? Prompt caching reuses computation for an identical prefix. A semantic cache reuses answers for similar questions and can return a wrong or another tenant’s answer.

### 13. Observability for LLM apps

**Definition:** Observability means understanding a system from its logs, metrics and traces, plus answer quality for LLM apps.

**Analogy:** A car dashboard shows the engine is running. You also need to know whether you are driving to the right place.

**Q:** What do you monitor beyond normal service metrics?

**A:** Per request: model and prompt version, input, output and cached tokens, TTFT, time per token, finish reason, tool calls, retrieval results and cost. OpenTelemetry traces tie the stages together. Quality is sampled and scored. Prompts may hold personal data, so redact, restrict and expire them.

**Follow-up:** Everything returns 200 but users complain. Check eval scores, truncations, retrieval misses and recent model or prompt changes.

### 15. AI gateways and model routing

**Definition:** An AI gateway is one entry point that applies authentication, limits and routing before requests reach models.

**Analogy:** A hospital reception that checks your ID and sends you to a general doctor or a specialist.

**Q:** What belongs in an AI gateway?

**A:** Authentication, per-tenant token budgets, rate limits, routing, fallback, caching, logging and policy checks. Business logic stays out. I start with rule-based routing by task and risk, and add a learned router only with evals that prove it. The gateway must be highly available because everything depends on it.

**Follow-up:** Self-hosted replicas? Route by queue depth and prefix affinity, not round robin.

### 16. Retries, rate limits and fallbacks

**Definition:** Retries repeat a failed call, rate limits cap usage, and fallbacks switch to another model or provider.

**Analogy:** A busy phone line: wait longer before each redial, and after a few tries call another branch.

**Q:** Your main provider starts returning 429 and 503. Design the behavior.

**A:** Honor Retry-After, use exponential backoff with jitter, and cap retries with a shared budget so layers do not multiply them. A circuit breaker moves traffic to a tested fallback. Limit by tokens as well as requests. Shed low-priority work first.

**Follow-up:** Why is fallback risky? Tool formats, context limits and behavior differ. Once a response has streamed, do not silently splice in another model.

```mermaid
flowchart LR
  App[Application] --> G[AI gateway: auth, limits, routing, retry]
  G --> P[Primary model]
  G -.on failure.-> F[Tested fallback]
```

### 27. Tracking GPU usage, memory and cost

**Definition:** Tracking who uses how much GPU time and memory, and what it costs.

**Analogy:** A separate electricity meter for every flat, plus one for the lights left on in empty rooms.

**Q:** Finance asks which team spent what. How?

**A:** Label workloads by team and model. Collect DCGM metrics into Prometheus and join them with allocation data and token counts. Charge for reserved GPUs, not just busy ones, and report idle cost separately.

**Follow-up:** Which alerts matter? GPU errors, memory pressure, thermal throttling, long queues and allocated GPUs idle for hours.

## Quality, security, data and delivery

### 14. LLM evals and regression testing

**Definition:** Evals are tests that score model output. Regression testing checks that a change did not break what worked.

**Analogy:** A fixed question paper given to every new version, with a marking scheme.

**Q:** How do you test something nondeterministic?

**A:** Keep a versioned dataset of real and adversarial cases. Use exact checks where possible: schema, tool choice, citations. Use a model judge for the rest, calibrated against human labels. Run repeatedly and gate on per-category thresholds, not one average.

**Follow-up:** A production failure appears. Add it to the set before fixing it.

### 19. Guardrails and prompt injection

**Definition:** Guardrails are checks and limits on model behaviour. Prompt injection is hostile text that tries to override instructions.

**Analogy:** A forged note telling a new office assistant to hand over the files. The safe fix is that the assistant has no key to the cabinet.

**Q:** A retrieved document tells the agent to email customer data outside. How do you stop it?

**A:** Assume the model can be tricked. No filter is complete. Treat retrieved text as untrusted, give tools least privilege with the user’s own identity, restrict outbound destinations and require approval for sensitive actions. Input and output classifiers are an extra layer, not the boundary.

**Follow-up:** Is a stronger system prompt enough? No.

### 25. Data pipelines for training and retrieval

**Definition:** Automated steps that collect, clean and deliver data for training or retrieval.

**Analogy:** A water treatment line: intake, filter, test, supply. A recall has to trace every pipe the water went through.

**Q:** A user deletes a document. Is it gone from the AI system?

**A:** Only if designed for it. I track lineage from source to chunk, embedding, cache and training set, then propagate deletes. Pipelines are incremental and idempotent, with quality checks, deduplication and permission metadata. A trained model cannot be cleanly edited, so keep sensitive data out of training.

**Follow-up:** How do you prevent train and test leakage? Deduplicate and split by source or time.

### 26. Access control and secrets

**Definition:** Access control decides who can do what. Secrets management stores and rotates keys and passwords.

**Analogy:** Office ID cards open only your floors, and the master keys stay in a logged locker.

**Q:** Secure an AI service on Azure.

**A:** Workload or managed identity instead of stored keys, Key Vault for the secrets that remain, private endpoints, and RBAC through Entra ID. Enforce document permissions at retrieval time, before text reaches the model. Rotate keys and audit access.

**Follow-up:** Why not let the model filter by permission? It is not a security control.

### 30. CI/CD for models and prompts

**Definition:** CI/CD automatically tests and releases changes, here to models, prompts and indexes.

**Analogy:** A new menu item is taste-tested, served to a few tables, then to everyone, with the old recipe kept.

**Q:** Design a release pipeline for a prompt or model change.

**A:** Version code, prompt, model, parameters and index together as one release. CI runs unit checks, evals, safety tests and a latency and cost budget. Deploy through shadow, then canary, with automatic rollback on errors, TTFT or quality. GitOps with Argo CD keeps the deployed state auditable.

**Follow-up:** What makes rollback fail? An index or schema that moved forward with no old copy.

```mermaid
flowchart LR
  C[Change] --> E[Evals, safety] --> S[Shadow] --> K[Canary] --> P[Production]
  K -.fails: roll back and fix.-> C
```

## System design rounds

Practise each aloud in 35 minutes. Spend the first five on traffic, token lengths, latency target, data sensitivity and budget.

### A. Company-wide RAG assistant

1. Ingestion: source connectors, parsing, chunking, embeddings, permission metadata.
2. Query path: gateway, auth, hybrid retrieval with permission filter, reranker, model, streamed answer with citations.
3. Operations: traces, evals, feedback and cost per team.
4. Defend: stale data, deletion, injection from documents, provider outage.

### B. Self-hosted LLM platform for 10 requests per second

1. Size it. At 500 output tokens that is 5,000 output tokens per second, plus prefill load.
2. Divide by measured per-GPU throughput at the latency target, then add failure headroom.
3. Run vLLM or an equivalent on a GPU node pool, with a gateway and queue-based autoscaling.
4. Defend: cold starts, GPU quota, zone failure, upgrades without dropping streams.

### C. Agent that remediates production incidents

This one plays to an SRE background.

1. Alert triggers a durable workflow that gathers logs, metrics and recent deployments.
2. The agent proposes a diagnosis with evidence, using read-only tools.
3. A human approves any change. Only pre-approved runbook actions run automatically.
4. Defend: wrong diagnosis, injected log content, repeated actions, blast radius.

### Questions to prepare from your own work

- [ ] The hardest production incident you handled: signal, diagnosis, fix, prevention.
- [ ] Something you automated, with the time or errors it saved.
- [ ] A Kubernetes or Terraform change that went wrong.
- [ ] Which AI topics here you have built, and which you have only read about.
