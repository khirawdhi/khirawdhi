# Khirawdhi Ray

I build tools to test security assumptions.

With over nine years in cybersecurity, I focus on how authority propagates through distributed systems, where trust boundaries fail, and how architecture can contain those failures.

One question I keep coming back to:

**Whose permissions does a service use when it acts for someone else?**

## What I build

### [ArchSec Reviewer](https://github.com/khirawdhi/archsec-reviewer)

I built a Python CLI that reads a YAML architecture, follows data flows across trust boundaries and generates a review with evidence and checks for engineers.

In the customer support example, the model can request a refund. The design assumes the backend checks permissions. The report traces the path to the refund tool and shows where to verify that assumption.

[Inspect the YAML](https://github.com/khirawdhi/archsec-reviewer/blob/main/examples/rag-system.yaml) · [Read the report](https://github.com/khirawdhi/archsec-reviewer/blob/main/reports/rag-security-review.md#ap-006) · [Run it locally](https://github.com/khirawdhi/archsec-reviewer#installation)

### [AgentSec Lab](https://github.com/khirawdhi/agentsec-lab)

I built two versions of the same document request to test what happens when an agent has more access than its user.

| Requested document | Check the agent alone | Check the user, agent and delegation |
| --- | --- | --- |
| Team report | Allow | Allow |
| Restricted finance report | Allow | Deny |

[Reproduce the experiment](https://github.com/khirawdhi/agentsec-lab/tree/main/labs/lab_001_confused_deputy#reproduce) · [Inspect the tests](https://github.com/khirawdhi/agentsec-lab/blob/main/tests/test_confused_deputy.py) · [Read my write-up](https://raykhira.com/confused-deputy-problem-ai-agents/)

## Other work

- [RAG Data Poisoning Lab](https://github.com/khirawdhi/Lab-rag-poison) — Compare how an assistant answers the same question when its sources change.
- [Secure Inference Architecture Blueprint](https://github.com/khirawdhi/Secure-Inference-Architecture-Blueprint) — Review where to enforce controls from retrieval through tool execution.
- [Threat Modeling Playbook](https://github.com/khirawdhi/zero-to-hero-threat-model) — Adapt threat models and validation plans for cloud services, AI applications and delivery pipelines.

[Website](https://raykhira.com/) · [Writing](https://raykhira.com/writing/) · [LinkedIn](https://linkedin.com/in/khirawdhi)
