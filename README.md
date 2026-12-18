<picture>
  <source media="(prefers-color-scheme: dark)" srcset="header-dark%20(1).svg">
  <img alt="Aagam Bothara. A trace of GET /aagam: backend at Brillio, cloud at UIC, rigtune for LLM inference, GPU energy research, hackathon wins, and fantasy, comics and games. 200 OK: open to MLOps, cloud and SDE roles from June 2027." src="header-light%20(1).svg" width="100%">
</picture>

Hi, I'm Aagam. I've shipped backend services in production, built cloud pipelines on AWS, and these days I mostly argue with GPUs. I'm an MS CS student at UIC (May 2027) and a researcher in the SPEAR Lab. Most of my projects start the same way: someone says a setting is faster, and I go measure it.

### Things my benchmarks taught me

**The fastest serving flags depend on the GPU.** Different model, different card, different winner. So I built [rigtune](https://github.com/Aagam-Bothara/rigtune), which measures instead of guessing. On an A100 it served 74% more tokens per second than the same command without it.

**A cached token is almost free.** It costs under 0.4% of the energy of recomputing it. APIs charge you about 10%. ([prefix-cache-energy](https://github.com/Aagam-Bothara/prefix-cache-energy))

**Slow requests are often just waiting in line.** Raising one limit took p95 time to first token from 6.4 s to 2.2 s and cut energy per token by 47%. ([llmtrace](https://github.com/Aagam-Bothara/llmtrace))

**Agents say "done" while the tests still fail.** [Joule](https://github.com/Aagam-Bothara/Joule) runs the tests anyway, and only calls the big model when the small one is truly stuck: 96% on MBPP at 0.39× the cost.

**"I don't know" is a feature.** Once my [RAG engine](https://github.com/Aagam-Bothara/rag-reliability-engine) learned to abstain, its false-answer rate fell from 53% to 11%.

### Pick your door

<details>
<summary><b>You're hiring for MLOps and inference</b></summary>
<br>

- [**rigtune**](https://github.com/Aagam-Bothara/rigtune): autotuner for vLLM, SGLang and llama.cpp. +74% throughput on an A100, on PyPI.
- [**llmtrace**](https://github.com/Aagam-Bothara/llmtrace): traces vLLM requests, scheduler steps and GPU telemetry to find what slowed things down.
- [**prefix-cache-energy**](https://github.com/Aagam-Bothara/prefix-cache-energy): what prefix caching really saves in energy, checked across 463K requests.
- [**IWC**](https://github.com/Aagam-Bothara/iwc-core): turns LLM benchmark workloads into seeded files you can rerun and diff.
- [**SGLang #21726**](https://github.com/sgl-project/sglang/pull/21726): merged.
- SPEAR Lab research on LLM inference efficiency and GPU energy.

</details>

<details>
<summary><b>You're hiring for cloud</b></summary>
<br>

- **UIC**: Denodo-to-AWS data pipeline behind a QuickSight AI agent for HR analytics. GitHub Actions to Lambda deploys with OIDC, and Glue catalog schema drift debugged.
- [**CASE**](https://github.com/Aagam-Bothara/CASE): compares AWS, Azure and GCP on live pricing and writes the Terraform.
- **Brillio**: Azure AD synced with a local database and ServiceNow through the Microsoft Graph API, plus Kubernetes deployments.
- **Royath**: ran an e-commerce platform on Kubernetes for about 50–100K users.
- 2nd place at the AWS x UIC Enterprise AI Hackathon.

</details>

<details>
<summary><b>You're hiring for SDE</b></summary>
<br>

- **Brillio**: microservices handling 500K+ requests a day across 5 services, 12+ zero-downtime releases, Kafka, GraphQL and Redis rate limiting.
- **Work4Flow**: built agentic knowledge-base generation on ServiceNow and cut latency by about 50%.
- [**Joule**](https://github.com/Aagam-Bothara/Joule): TypeScript agent runtime with 1,442 passing tests. Runs the real check before trusting an agent.
- [**RAG Reliability Engine**](https://github.com/Aagam-Bothara/rag-reliability-engine): FastAPI service with hybrid FAISS + BM25 retrieval and a gate that answers, asks or abstains.

</details>

### Side quests

- Won the Smart India Hackathon 2022, a national competition, with a handwritten text recognition system.
- Built BrainHook, a learning game where you collect artifacts while working through DSA problems.

### Say hi

Open to full-time MLOps, cloud and SDE roles from June 2027. I reply faster than a cold vLLM start.

[aagambothara.io](https://aagambothara.io) &nbsp;&nbsp; [LinkedIn]((https://www.linkedin.com/in/aagam-sachin-bothara/) &nbsp;&nbsp; [aboth@uic.edu](mailto:aboth@uic.edu)
