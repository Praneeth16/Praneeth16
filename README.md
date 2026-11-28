# Praneeth Paikray

Solutions Architect & AI Systems Engineer at Databricks (Bengaluru), working on **verifiable RL environments (RLVR)**, **agent harnesses**, and **regulated Healthcare & Life Sciences (HLS)** AI systems.

[Blog](https://praneeth16.github.io) · [X (@Paiky16)](https://x.com/Paiky16)

---

## RL Environments & Verifiable Evaluation (RLVR)

| Project | Description | Status / Proof |
|---|---|---|
| [**trialvault-rl-gym**](https://github.com/Praneeth16/trialvault-rl-gym) | Multi-task Harbor v1.4 + RewardKit brownfield HLS RL Gym: (1) multi-DB HIPAA Safe Harbor + ICH E6 consent withdrawal vs 21 CFR Part 11 & CDISC SDTM retention, and (2) 21 CFR §312.32 IND 7d/15d SUSAR reporting vs ICH E9 selective IWRS unblinding & study blinding wall. 66 paired black-box checks across 17 criteria, 4 independent oracle architectures, 30/30 mutant kills, and 12-run Claude & Codex calibration logs. | [![CI](https://github.com/Praneeth16/trialvault-rl-gym/actions/workflows/ci.yml/badge.svg)](https://github.com/Praneeth16/trialvault-rl-gym/actions/workflows/ci.yml) |
| [**hls-oracle-tasks**](https://www.kaggle.com/datasets/paiky1995/hls-oracle-tasks) | 39 sandboxed HLS bug-repair tasks and 40 single-line convention mutants across `lifelines` and `pydicom` with specification-derived hidden oracles (15% of faults survive upstream test suites). | Published dataset (Kaggle) |
| [**eval-harness**](https://github.com/Praneeth16/eval-harness) | Self-evolving evaluation harness for production agents. | Public repo |
| [**What is an RL environment?**](https://x.com/Paiky16/status/2103871510784168299) | Plain-language breakdown of RLVR environments, verifier design, decoy checks, and container anti-reward-hacking (`MiMo-V2.6-RL-oss`). | Published article |

---

## Agent Harnesses, Context Systems & HLS

- [**agent-harness-engineering**](https://github.com/Praneeth16/agent-harness-engineering) — Companion code for *Agent Harness Engineering* (zero-dependency harness kernel + regulated HLS clinical eligibility modules).
- [**hls-skills (Vital Skills)**](https://github.com/databricks-industry-solutions/hls-skills) — Open-source Agent Skills for Health & Life Sciences workflows (including HIPAA Safe Harbor `phi-deidentifier` and skill-eval CI).
- [**dspy-weightspace**](https://github.com/Praneeth16/dspy-weightspace) — Weight-space programming as a DSPy optimizer: a frontier LM inspects and patches a small local model's weights.
- [**ontobricks**](https://github.com/Praneeth16/ontobricks) — Context Factory turning Unity Catalog tables into certified knowledge graphs exposed to AI agents via MCP.
- [**databricks-agent-loop**](https://github.com/Praneeth16/databricks-agent-loop) — Trace a bad agent tool call end-to-end from trace to SQL row, regression test, and fine-tuned model.
- [**databricks-genie-enterprise-context-kit**](https://github.com/Praneeth16/databricks-genie-enterprise-context-kit) — Starter templates for enterprise Genie context, `SKILL.md` playbooks, and memory audits.
