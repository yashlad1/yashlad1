## Hi, I'm Yash

I build cloud infrastructure and try to make it hard to break.

My focus is cloud, platform and DevSecOps engineering. Most of what I build is some
mix of AWS, Terraform, Linux and Python, usually with a security angle. I like
problems where the answer has to be provable rather than plausible.

I'm finishing an MS in Computer Science at Northeastern University (Khoury College)
in Boston, graduating December 2026. I'm looking for cloud, platform, infrastructure,
SRE or security engineering roles, and I'm happy to relocate.

### What I've built

**[zero-trust-bastion-ssm](https://github.com/yashlad1/zero-trust-bastion-ssm)** · Terraform, AWS
A cloud network with no doors. 21 components with no internet gateway, no public
addresses and no SSH keys, so remote login credentials are removed as an attack
surface instead of defended. Admins keep full access through AWS Systems Manager
over four private endpoints, verified on live infrastructure. Five reusable Terraform
modules, about 590 lines, enforcing encrypted disks, least privilege and full traffic
logging to CloudWatch.

**[self-healing-asg](https://github.com/yashlad1/self-healing-asg)** · Terraform, AWS
A web platform that repairs itself across two availability zones. Failed servers are
detected, pulled from service and replaced with nobody involved. I tested it by
destroying a live server: full capacity was back in 2m33s, the replacement was
serving real traffic at 3m28s, with zero downtime and zero failed requests. Five
Terraform modules, about 680 lines and 20 AWS resources, scaling 2 to 6 instances
on CPU with rolling releases.

**[cloudtrail-sentry](https://github.com/yashlad1/cloudtrail-sentry)** · Python, AWS
Reads CloudTrail logs and flags risky activity: root usage, failed logins, access key
creation, public S3 buckets, security group changes, and CloudTrail or GuardDuty
tampering. Also analyses IAM policies for wildcards, unrestricted resources,
iam:PassRole and privilege escalation paths. Every finding carries a severity, the
affected resource, a timestamp and how to fix it. It makes no AWS API calls and needs
no credentials, so there is nothing to leak. Exit codes are CI friendly.

**[Aedifex](https://github.com/yashlad1/Aedifex)** · Python, FastAPI, PostgreSQL, React
Turns construction contracts and spreadsheets into conclusions an auditor can defend.
Every reported figure traces back to the exact page it came from. The interesting part
is the split between AI and arithmetic: language models only interpret text, while
1,900 lines of ordinary rule code run every calculation and compliance check, so no
financial figure is ever an unverifiable guess. 26K lines of Python, an eight stage
pipeline, 17 tables, a 28 endpoint API and 1,175 automated tests.

Also built, not yet public: a Kubernetes misconfiguration scanner, a zero-dependency
job harvester that pulls roughly 11,000 postings a run from six applicant tracking
APIs, and a distributed file store in Go using gRPC, consistent hashing and SHA-256
integrity checks.

### Experience

**Software Engineer Intern, Axis Bank (Freecharge)** · Pune, India · 2023
Payments platform, on the security and APIs side. Built React and Redux components
for wallet recharge, transaction history and authentication flows, and worked with
the backend team on REST integration for real time payment flows.

### Tools I reach for

**Cloud** AWS (EC2, VPC, IAM, S3, EKS, EBS, ECR, CloudTrail, CloudWatch, GuardDuty, SSM, SNS)
**Infrastructure** Terraform, Docker, Kubernetes, Linux (Ubuntu, Kali), Nginx, CI/CD
**Languages** Python, Go, Java, Bash, C++, JavaScript
**Data** PostgreSQL, MongoDB, Redis
**Security** Splunk, Wireshark, Nmap, Burp Suite, Fail2Ban, OpenSSL, IAM policy analysis
**Testing** Pytest, Hypothesis, mutation testing, mypy, static analysis

### Certifications

- CompTIA Security+ (SY0-701)
- AWS Certified AI Practitioner
- AWS Certified Cloud Practitioner

### Reach me

- LinkedIn: https://www.linkedin.com/in/yash-lad01/
- Email: lad.yas@northeastern.edu

Happy to talk about infrastructure. I answer messages.
