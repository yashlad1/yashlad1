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
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=3500&pause=900&color=58A6FF&center=true&vCenter=true&width=650&lines=Cloud%2C+platform+and+DevSecOps+engineering;Terraform+%7C+AWS+%7C+Linux+%7C+Python+%7C+Go;I+build+infrastructure+and+try+to+break+it+first" alt="What I do"/>
</p>

---

### About

I build cloud infrastructure and try to make it hard to break.

Most of what I ship is some mix of AWS, Terraform, Linux and Python, usually with a
security angle. I like problems where the answer has to be provable rather than
plausible, which is why my projects tend to end in a number: 2m33s to recover, 21
components, 1,175 tests.

Finishing an MS in Computer Science at **Northeastern University** (Khoury College),
Boston, graduating **December 2026**. Looking for cloud, platform and infrastructure
engineering roles.

---

### Things I've built

#### [zero-trust-bastion-ssm](https://github.com/yashlad1/zero-trust-bastion-ssm)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Zero Trust](https://img.shields.io/badge/Zero%20Trust-C8202F?style=flat-square)

A cloud network with no doors. 21 components, no internet gateway, no public addresses,
no SSH keys, so login credentials are removed as an attack surface instead of defended.
Admins keep full access through AWS Systems Manager over four private endpoints, proven
on live infrastructure. Five reusable Terraform modules, about 590 lines, enforcing
encrypted disks, least privilege and full traffic logging.

#### [self-healing-asg](https://github.com/yashlad1/self-healing-asg)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

A web platform that repairs itself across two availability zones. Failed servers are
detected, pulled from service and replaced with nobody involved. I tested it by
destroying a live server: full capacity back in **2m33s**, replacement serving real
traffic at **3m28s**, zero downtime and zero failed requests. Five modules, 20 AWS
resources, 2 to 6 instance autoscaling, rolling releases.

#### [cloudtrail-sentry](https://github.com/yashlad1/cloudtrail-sentry)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![DevSecOps](https://img.shields.io/badge/DevSecOps-0A9EDC?style=flat-square)

Reads CloudTrail logs and flags root usage, failed logins, public S3 buckets, risky
security group changes and GuardDuty tampering. Analyses IAM policies for wildcards,
`iam:PassRole` and privilege escalation paths. Every finding carries a severity, the
affected resource and how to fix it. Makes no AWS API calls and needs no credentials,
so there is nothing to leak. CI-friendly exit codes.

#### [kubescan](https://github.com/yashlad1/kubescan)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![DevSecOps](https://img.shields.io/badge/DevSecOps-0A9EDC?style=flat-square)

Reads Kubernetes YAML before it ever reaches a cluster and says what is wrong with it.
Thirteen rules covering privileged containers, host namespace sharing, hostPath mounts,
containers running as root, missing resource limits, untagged images and secrets sitting
in plaintext. It never talks to a cluster, so it runs against a manifest in a pull
request. JSON for machines, a table for humans, an exit code that fails the build.
124 tests, 96% coverage.

#### [authwall-gateway](https://github.com/yashlad1/authwall-gateway)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

An API gateway in Go that decides whether a request deserves to reach anything behind it.
JWT with revocation, TOTP multi-factor that works with Google Authenticator, Argon2
password hashing, Redis-backed sessions, and a token bucket that makes brute force
expensive. Each attempt is scored on device fingerprint, IP reputation, location change
and time of day before it is allowed through. Postgres for users, Prometheus for metrics.

#### [distributed-file-store](https://github.com/yashlad1/distributed-file-store)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Fault-tolerant storage in Go. gRPC streaming at 30 to 40 MB/s, consistent hashing over
150 virtual nodes per physical node, SHA-256 checksums that detect and repair corruption
on read, and automatic failover when a node dies.

#### [Aedifex](https://github.com/yashlad1/Aedifex)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

Turns construction contracts and spreadsheets into conclusions an auditor can defend.
Every reported figure traces back to the exact page it came from. The interesting part
is the split between AI and arithmetic: language models only interpret text, while 1,900
lines of ordinary rule code run every calculation, so no financial figure is ever an
unverifiable guess. 26K lines of Python, an eight stage pipeline, 17 tables, a
28-endpoint API, 1,175 automated tests.

#### MonoDETR + Depth Anything V2 — deep learning final project
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

Monocular 3D object detection: working out where a car is in 3D space from one ordinary
camera image, no LiDAR. I paired a transformer detector with a depth foundation model and
asked a narrow question. Does it matter *how* you fuse them, or only how good the depth is?

It matters far more than the depth does. Across six fusion designs the same Depth Anything
V2 maps produced KITTI moderate AP anywhere from 10.50 to 19.92. The best of them,
depth-as-attention, reached **28.01 / 19.92 / 17.32** on easy/moderate/hard against a
21.85 / 15.35 / 12.33 baseline, and beat the published MonoDETR result on hard.

Trained and evaluated on Northeastern's remote Tesla GPU cluster.

#### [pokercpp](https://github.com/yashlad1/pokercpp)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

Texas Hold'em on the command line in C++17. A multithreaded bot, MVC separation, and hand
evaluation that has to be correct every single time or the game is pointless.

---

### Tools I reach for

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

### Experience

**Software Engineer Intern**, Axis Bank (Freecharge) · Pune, India · 2023
Payments platform, security and APIs. Built React and Redux components for wallet
recharge, transaction history and authentication flows, and worked with the backend
team on REST integration for real-time payment flows. First place I worked inside a
real enterprise SDLC: Jenkins, Bitbucket, Jira and Confluence, with code review and
release process attached.

---

<p align="center">
  Happy to talk about infrastructure. I answer messages.
</p>
