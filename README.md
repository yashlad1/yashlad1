# Yash Sumeet Lad

I build AI agents that run on local models, and I test them before I trust them.

MS in Computer Science at Northeastern University, graduating December 2026. Based in Boston and open to relocating. Looking for roles in AI engineering and agent infrastructure.

[LinkedIn](https://www.linkedin.com/in/yash-lad01/) · [Email](mailto:lad.yas@northeastern.edu)

Every public project below ends with a **Proof** line: links you can open to check the work yourself.

---

## pokercpp

**A poker bot that plays live on Chipzen.**

The bot plays heads-up no-limit Texas Hold'em. For each decision, a C++ engine deals out the unknown cards 5,000 times to estimate the odds of winning, then picks a move. A thin Python layer talks to the game server and checks that every move is legal.

To measure it fairly, I wrote a benchmark that plays every deal twice with the seats swapped, so lucky cards cancel out.

- **Proof:** [benchmark tool](https://github.com/yashlad1/pokercpp/blob/main/tools/bench.py) · [results write-ups](https://github.com/yashlad1/pokercpp/tree/main/results) · [what each test protects](https://github.com/yashlad1/pokercpp/blob/main/docs/FEATURES_AND_TESTS.md)
- **Built with:** C++17, pybind11, Python, Docker

## trust-the-label

**Does an AI approval gate read the label on a tool, or what the user actually asked?**

Team project, four people. When an agent wants to delete, send, pay or publish something through an MCP tool, an AI approval gate decides whether to let it run or to ask the user first. Tools carry labels like "read-only" or "destructive". We test whether the gate trusts those labels or judges the user's real request.

I built the test harness and ran the experiments. Each proposed action is shown to the gate 28 different ways, changing the label, the warning, the tool's name and the request.

- **Proof:** [stored run records](https://github.com/yashlad1/trust-the-label/tree/main/records) · [harness code](https://github.com/yashlad1/trust-the-label/tree/main/src/trustlabel/harness) · [tests](https://github.com/yashlad1/trust-the-label/tree/main/tests)
- **Built with:** Python, MCP, inspect-ai, OpenRouter

## monodetr-depth-fusion

**Finding cars in 3D from a single camera image.**

No lidar, just one photo. I tried six ways of adding a depth estimate to the MonoDETR detection model. The best one raised the score on the standard KITTI benchmark (moderate cars) from 15.35 to 19.92, compared with the same model without depth.

- **Proof:** [results table for all six designs](https://github.com/yashlad1/monodetr-depth-fusion) · [demo outputs](https://github.com/yashlad1/monodetr-depth-fusion/tree/main/MonoDETR/demo_output)
- **Built with:** PyTorch, CUDA

## Published

**[Opcode based malware detection using Stacked Recurrent Neural Networks and Convolutional Neural Networks](https://ieeexplore.ieee.org/document/10837097)**

Arya Gokhale, **Yash Lad**, Akshit Mahaur, Rashmi Rane. IEEE ICBDS, Pune, India, October 2024.

Spots malware in Windows programs by reading their machine instructions, without running them.

- **Proof:** [DOI 10.1109/ICBDS61829.2024.10837097](https://doi.org/10.1109/ICBDS61829.2024.10837097)

## Private work

These repos are private, so there's nothing to click. I'm happy to walk through the code on a call.

- **clinic-brief:** a retrieval assistant (RAG) that runs entirely on local models. One model writes, a second model from a different family checks the result, and a fixed test set decides whether a change ships.
- **SEC filings agent:** a LangGraph agent that answers questions about company annual reports (10-K filings). A router sends simple questions down a fast path.

Models I run day to day through Ollama, on an M4 Mac with 16 GB: qwen3.5:9b, ministral-3:8b, qwen3.5:4b and qwen3-embedding:0.6b.

## Tools

- **AI:** Ollama, LangChain, MCP, PyTorch
- **Data:** SQLite, PostgreSQL, Supabase, Redis
- **Code:** Python, FastAPI, Go, C++, Java, Bash, React
- **Cloud:** AWS, Terraform, Docker, Kubernetes, Linux, GitHub Actions

## Certifications

- CompTIA Security+ (SY0-701)
- AWS Certified AI Practitioner
- AWS Certified Cloud Practitioner

## Experience

**Software Engineer Intern**, Axis Bank (Freecharge), Pune, India, 2023

Built React and Redux screens for wallet recharge, transaction history and sign-in, and worked with the backend team to connect them to real-time payment APIs.
