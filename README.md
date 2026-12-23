# Meruyert Oshayeva

**SOC analyst — detection engineering, threat hunting, and incident response.**

I build evidence-first workbenches: deterministic, tested systems where every number in the live demo traces back to an event, a rule, or a test.

## Featured workbenches

| Project | Live | What it does |
| --- | --- | --- |
| **[Penumbra](https://github.com/Meruyert5/penumbra)** | [Open workbench](https://meruyert5.github.io/penumbra/) | **Detection & response.** 50 Sigma rules compiled to Elasticsearch EQL/KQL, run across 494,254 events, correlated into 8 specs and 3 investigated cases. 80 tests. |
| **[Apsis](https://github.com/Meruyert5/apsis)** | [Open workbench](https://meruyert5.github.io/apsis/) | **Cloud identity.** 64 AWS accounts and 1,024 identities resolved into 512 privilege-escalation routes, and the minimum cut (128 edges) that closes them all. 500,000 CloudTrail events. 118 Python + 19 logic tests. |
| **[Limen](https://github.com/Meruyert5/limen)** | [Open workbench](https://meruyert5.github.io/limen/) | **Network threat hunting.** 35 public packet captures parsed with Zeek and Suricata into 493,620 normalized events, 5 hunts, 12 detections, and a PCAP-to-detection walkthrough. 185 tests. |

All three are MIT-licensed and pass CI. They connect as a suite: Apsis (cloud identity) and Limen (network) each deliver a structured handoff pack into Penumbra, the detection and response hub.

## How I work

- **Evidence over claims** — every number traces to an event, a rule, or a test; synthetic data and limits are stated up front.
- **Detections as software** — rules are versioned, compiled, tested, and regression-checked in CI.
- **Reproducible by design** — deterministic runs that rebuild the data, the analysis, and the published site.

## Focus

- Detection engineering: Sigma, MITRE ATT&CK coverage, EQL/KQL, correlation, tuning, triage
- Network forensics: Zeek, Suricata, PCAP analysis, C2 and DNS hunting
- Cloud identity: IAM privilege escalation, attack-path graphs, minimum cut
- AI agent safety: pre-tool-call guardrails and benchmarks

## Tooling

- **[Interlock](https://github.com/Meruyert5/interlock)** - pre-tool-call guardrails for AI agents: TOML policy checks, canonical matching, an MCP stdio proxy, a JSONL audit log, a 153-case bypass corpus, and a [live interactive workbench](https://meruyert5.github.io/interlock/).

## Also on GitHub

- [after-the-alert-bench](https://github.com/Meruyert5/after-the-alert-bench) — benchmark harness for *After the Alert*, measuring whether timely guardrail interventions prevent harm without breaking benign work.
- Personal study projects — [CompTIA Security+ SY0-801 notes](https://github.com/Meruyert5/CompTIA-Security-SY0-801) and a [Physics II exam trainer](https://github.com/Meruyert5/physics2-final-lab).

## Contact

[meruyertoshayeva2@gmail.com](mailto:meruyertoshayeva2@gmail.com) · [LinkedIn](https://www.linkedin.com/in/meruyert-oshayeva/)
