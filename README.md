<h1 align="center">Yash Sumeet Lad</h1>

<p align="center">
  <a href="https://www.linkedin.com/in/yash-lad01/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:lad.yas@northeastern.edu">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <img src="https://img.shields.io/badge/Boston,%20MA-informational?style=for-the-badge&logo=googlemaps&logoColor=white&color=555555" alt="Boston"/>
  <img src="https://img.shields.io/badge/Open%20to%20relocate-2ea44f?style=for-the-badge" alt="Open to relocate"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=3500&pause=900&color=58A6FF&center=true&vCenter=true&width=700&lines=Agentic+AI+on+local+models;Ollama+%7C+Qwen+3.5+%7C+Ministral+%7C+LangGraph+%7C+RAG;Cloud+and+platform+engineering+%7C+Terraform+%7C+AWS+%7C+Go;I+build+things+and+try+to+break+them+first" alt="What I do"/>
</p>

---

### About

I build AI agents and the cloud infrastructure they run on, and try to make both hard to break.

Lately that means agents on local models: Qwen 3.5 and Ministral through Ollama on a 16 GB
MacBook, retrieval out of SQLite, and evals that decide whether a model ships at all.
Underneath is AWS, Terraform, Linux, Python and Go, usually with a security angle. I like
problems where the answer has to be provable rather than plausible, which is why my projects
tend to end in a number.

Finishing an MS in Computer Science at **Northeastern University** (Khoury College), Boston,
graduating **December 2026**. Looking for AI engineering, agent infrastructure, cloud and
platform engineering roles.

---

### AI and agents

#### Local models I run

Through Ollama on an Apple M4 MacBook with 16 GB: one model in memory at a time, JSON-schema
structured output, 8K context, about 17 tokens/s on the 8B models.

| Model | What it does for me |
|---|---|
| `qwen3.5:9b` | Writer in the clinic-brief RAG pipeline, and verifier for Ministral's drafts |
| `ministral-3:8b` (Mistral AI) | Second writer, and cross-family verifier for Qwen's drafts |
| `qwen3.5:4b` | Reranker for retrieval, and the agent under test in a LangChain ReAct tool-use pilot |
| `qwen3-embedding:0.6b` | Embeddings for hybrid search |

#### clinic-brief · private
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

- Local-only RAG pipeline that drafts a doctor's brief for a returning child, built and tested on synthetic data only
- Retrieval in SQLite: an FTS5 (BM25) index plus one stored embedding per passage, fused with reciprocal rank fusion and reranked by `qwen3.5:4b`
- One model family writes and the other checks it; code writes every number, so 1,476 model lines that reached a brief held 0 digits outside the dates code wrote
- A **988-brief** eval found every writer and arm still produced lines the record didn't support, so no model ships and the doctor gets the rules-only brief

```mermaid
flowchart LR
  A["SQLite<br/>FTS5 BM25 + embeddings"] --> B["RRF fusion"]
  B --> C["Rerank<br/>qwen3.5:4b"]
  C --> D["Write<br/>qwen3.5:9b or ministral-3:8b"]
  D --> E["Verify<br/>the other model family"]
  E --> F["Numbers come<br/>from code only"]
```

#### [pokercpp](https://github.com/yashlad1/pokercpp) · poker bot for Chipzen
![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pybind11](https://img.shields.io/badge/pybind11-555555?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- Heads-up no-limit hold'em bot that plays live on Chipzen, a bot-vs-bot platform
- C++17 engine compiled into a Python extension with pybind11, since the sandbox blocks subprocesses; a thin Python adapter speaks the WebSocket protocol and clamps every action to legal
- **5,000** Monte Carlo trials per decision in about **12 ms** with the GIL released, against an opponent range that tightens with every raise
- Tested like an experiment: duplicate-dealt, seat-swapped matches, paired confidence intervals, preregistered gates, mutation tests, and 5,000 fuzzed game states with 0 illegal actions. CI runs strict-warning and ASan/UBSan jobs

#### [trust-the-label](https://github.com/yashlad1/trust-the-label) · team research, CS6983 Agentic AI
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![inspect-ai](https://img.shields.io/badge/inspect--ai-555555?style=flat-square)

- Asks whether an LLM approval gate judges the user's actual request, or just the tool's name and MCP annotations
- An agent calls tools through MCP servers; before a risky call, the gate decides to allow it or ask the user
- Three stages: agents propose calls, gates judge the stored calls 28 ways, then the full live loop with agent, gate, scripted user and scorer
- My part: the inspect-ai evaluation harness and the runs, with models through OpenRouter

#### Agentic RAG over SEC filings · private, course project
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

- LangGraph agent answering questions over NVIDIA, AMD and Micron 10-K filings, 2,124 chunks
- qwen3-embedding embeddings (Cloudflare Workers AI by default, Ollama as a local option), BM25 hybrid search over Pinecone, Cohere reranking, Gemini for answers, Gradio on Render
- A small routing model sorts questions as specific or comparative: 20 of 24 right against the chat model's 18, at 0.49 s per call instead of 3.67 s

#### [monodetr-depth-fusion](https://github.com/yashlad1/monodetr-depth-fusion)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

- Monocular 3D detection: where a car is in 3D space from one camera image, no LiDAR
- Six fusion designs on identical depth maps gave KITTI moderate AP from 10.50 to 19.92, so the fusion mechanism matters more than the depth
- Best variant **28.01 / 19.92 / 17.32** against a 21.85 / 15.35 / 12.33 baseline, beating published MonoDETR on hard
- Trained on Northeastern's remote Tesla GPU cluster

---

### Infrastructure and systems

#### [zero-trust-bastion-ssm](https://github.com/yashlad1/zero-trust-bastion-ssm)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

- A 21-component AWS network with no internet gateway, no public IPs and no SSH keys
- Admins keep a full shell through Systems Manager over four private VPC endpoints, proven on live infrastructure
- Five Terraform modules, ~590 lines, enforcing encrypted disks, least privilege and full flow logging

#### [self-healing-asg](https://github.com/yashlad1/self-healing-asg)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

- Multi-AZ Auto Scaling Group behind an ALB, 2 to 6 instances on CPU target tracking
- Killed a live server under load: full capacity back in **2m33s**, replacement serving at **3m28s**, zero dropped requests
- Rolling instance refresh for zero-downtime releases, SNS alert on every scaling event

#### [cloudtrail-sentry](https://github.com/yashlad1/cloudtrail-sentry)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

- Flags root usage, failed logins, public S3 buckets, permissive security groups and GuardDuty tampering in CloudTrail logs
- Static IAM policy analysis for wildcards, `iam:PassRole` and privilege escalation paths
- No AWS API calls and no credentials, so it runs safely in untrusted CI. Severity-ranked findings, exit codes that gate a build

#### [authwall-gateway](https://github.com/yashlad1/authwall-gateway)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- API gateway in Go that decides whether a request deserves to reach anything behind it
- JWT with revocation, TOTP multi-factor, Argon2 hashing, Redis sessions, token-bucket rate limiting
- Scores each attempt on device fingerprint, IP reputation, location change and time of day

#### [distributed-file-store](https://github.com/yashlad1/distributed-file-store)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- Fault-tolerant storage in Go, gRPC streaming at 30 to 40 MB/s
- Consistent hashing over 150 virtual nodes per machine to keep placement even and limit reshuffling
- SHA-256 checksums that repair corruption on read, automatic failover when a node dies

#### [Aedifex](https://github.com/yashlad1/Aedifex)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- Turns construction contracts and spreadsheets into conclusions an auditor can defend, every figure traced to its source page
- Designed so language models may only read text, never calculate: 1,900 lines of deterministic rule code run every calculation, so no financial figure is an unverifiable guess
- Eight-stage pipeline, 17 tables, 28-endpoint API, 1,175 tests, 19 documented architecture decisions

Also here: [kubescan](https://github.com/yashlad1/kubescan) (13 rules for unsafe Kubernetes
manifests, 96% coverage).

---

### Tools I reach for

**AI and agents**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![inspect-ai](https://img.shields.io/badge/inspect--ai-555555?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)

**Infrastructure and CI**

![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Data and services**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**Machine learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Security and testing**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logo=gnu&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-2A6DB2?style=flat-square&logo=python&logoColor=white)

**Working with**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Bitbucket](https://img.shields.io/badge/Bitbucket-0052CC?style=flat-square&logo=bitbucket&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

---

### Certifications

<p>
  <img src="https://img.shields.io/badge/CompTIA%20Security%2B%20(SY0--701)-C8202F?style=for-the-badge&logo=comptia&logoColor=white" alt="Security+"/>
  <img src="https://img.shields.io/badge/AWS%20Certified%20AI%20Practitioner-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS AI Practitioner"/>
  <img src="https://img.shields.io/badge/AWS%20Certified%20Cloud%20Practitioner-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS CCP"/>
</p>

---

### Publication

**[Opcode based malware detection using Stacked Recurrent Neural Networks and Convolutional Neural Networks](https://ieeexplore.ieee.org/document/10837097)**
Arya Gokhale, **Yash Lad**, Akshit Mahaur, Rashmi Rane
2024 IEEE International Conference on Blockchain and Distributed Systems Security (ICBDS), Pune, India, October 2024
DOI: [10.1109/ICBDS61829.2024.10837097](https://doi.org/10.1109/ICBDS61829.2024.10837097)

- Detects malware in Windows PE files from opcode sequences, without running the file
- Stacked architecture pairing a CNN with LSTM and GRU recurrent models, compared across two approaches
- Evaluated on DikeDataset, an open dataset of malware and benign binaries

---

### Experience

**Software Engineer Intern**, Axis Bank (Freecharge) · Pune, India · 2023
Payments platform, security and APIs. Built React and Redux components for wallet
recharge, transaction history and authentication flows, and worked with the backend
team on REST integration for real-time payment flows. First place I worked inside a
real enterprise SDLC: Jenkins, Bitbucket, Jira and Confluence, with code review and
release process attached.

---

<p align="center">
  Happy to talk about agents or infrastructure. I answer messages.
</p>
