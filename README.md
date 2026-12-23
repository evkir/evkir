# evkir

**I break multi-agent AI systems.**

Independent security researcher, offensive security practitioner and tool developer.

I investigate the gap between what a system claims and what it actually enforces: who an agent trusts, what authority it delegates, which security properties survive execution, and what the evidence really proves.

My work spans agentic and embodied AI security, protocol security, and post-quantum cryptography verification. I publish my independent research and open-source engineering under [MASec Lab](https://maseclab.com/).

**Open to full-time AI security research, offensive security and security engineering roles, as well as long-term contracts.**

[LinkedIn](https://www.linkedin.com/in/evgeny-kiryak/) · [Research](https://maseclab.com/research/) · [ORCID](https://orcid.org/0009-0001-9871-2924) · [Hack The Box](https://app.hackthebox.com/users/3039943)

---

## Flagship projects

### [MAS-Sentry-Toolkit (MST)](https://github.com/evkir/mas-sentry-toolkit)

**Security auditing for agentic and multi-agent systems.**

MST examines the security properties of agent protocols and messaging systems, including MCP, A2A, MQTT and AMQP. Its protocol-level checks are designed around observed behaviour rather than an LLM's assessment of metadata. Behavioural fingerprinting remains explicitly probabilistic.

- Reference SDK integration and reproducible laboratory fixtures.
- Evidence-backed findings, explicit coverage gaps, and SARIF/HTML reporting.
- Agent behavioural baselining (ABFP) and mapping to the OWASP Agentic Top 10.
- Local analysis and automated regression testing.

[Repository](https://github.com/evkir/mas-sentry-toolkit) · [PyPI](https://pypi.org/project/mas-sentry-toolkit/) · [Security policy](https://github.com/evkir/mas-sentry-toolkit/blob/main/SECURITY.md)

### [CyberAI](https://github.com/evkir/CyberAI)

**AI-native security testing and assessment platform.**

CyberAI is a multi-agent engineering project that coordinates specialist security agents and produces structured, reviewable findings. Its research focus is the AI supply chain: MCP integrations, LLM-enabled applications, and trust boundaries around external tools and data.

- Coordinated specialist agents and structured reporting.
- Trust-boundary controls for untrusted model inputs and tool outputs.
- Support for local inference and reproducible evaluation.
- Published benchmarks, documented scope restrictions and known limitations.

[Repository](https://github.com/evkir/CyberAI) · [PyPI](https://pypi.org/project/cyberai/) · Apache-2.0

CyberAI is an agent-based security platform, while MST evaluates the protocols and systems agents use.

---

## What I'm building now

### [HopScope](https://github.com/evkir/hopscope) — A2A delegation security

A controlled measurement range and deterministic auditor for authority changes across multi-hop agent delegation chains. It distinguishes attempted policy violations from resulting effects and evaluates the relationship between permissions held and permissions granted along each recorded edge.

- Simulated research range with reproducible results.
- Offline auditing of recorded A2A traffic.
- SARIF and CI integration for repeatable policy checks.

[Related research](https://maseclab.com/research/hopscope/) · Apache-2.0

### [PQLatte](https://github.com/evkir/pqlatte) — post-quantum verification

A verification framework for evidence-backed cryptographic assessment. A server advertising a post-quantum algorithm and a client actually negotiating it are different outcomes. Successful negotiation, in turn, does not establish the correctness of the underlying implementation.

The framework distinguishes five outcomes:

- Absent
- Supported
- Negotiated
- Verified
- Inconclusive

Its scope includes TLS, SSH, implementation checks and structured JSON, SARIF and CBOM reports.

[Related research](https://maseclab.com/research/supported-not-negotiated/) · Apache-2.0

Both projects share the same principle: a security claim should not exceed the available evidence.

---

## Research

### [Privilege-Differential Drift (PDD)](https://github.com/evkir/privilege-differential-drift)

**Completed and published — December 2026.**

A pre-registered study of whether the privilege gap between a writer agent and a consumer agent predicts mandate inflation when no adversary is present.

| Experimental outcome | Result |
|---|---:|
| Total attempts | 6,595 |
| Valid runs | 5,887 |
| Open-weight model families | 3 |
| Observed candidate inflation events | 0 |
| One-sided 95% upper bound on MIR | 0.051% |

H1 and H2 were refuted under the registered criteria. The null result applies to the tested setup, not to all possible agent architectures or model families.

The [protocol, results, and limitations](https://github.com/evkir/privilege-differential-drift/blob/main/PREREGISTRATION.md), harness and analysis code are public.

### Research frameworks

- **ABFP — Agent Behavioural Fingerprinting:** behavioural baselines for identifying deviation in non-deterministic agent populations.
- **HCAP — Hierarchical Capability & Attestation Protocol:** a proposed framework for establishing the origin and limits of delegated authority.

### Selected publications

- [Clean Cards, Inflated Edge](https://maseclab.com/research/hopscope/) — why observed delegation edges matter more than declared agent capabilities.
- [Supported, Not Negotiated](https://maseclab.com/research/supported-not-negotiated/) — separating cryptographic capability from observed negotiation and implementation evidence.
- [Specified, Not Enforced](https://maseclab.com/research/specified-not-enforced/) — where MCP authorization requirements can be independently assessed.

More research and technical writing: [maseclab.com/research](https://maseclab.com/research/).

---

## Other open-source work

| Project | Focus |
|---|---|
| [PandaGate](https://github.com/evkir/pandagate) | Evidence-based PR triage for maintainers; benchmarked on 200 merged pull requests across ten open-source projects. |
| [PandaGate-live](https://github.com/evkir/pandagate-live) | Demonstration and integration test repository for PandaGate. |
| [Phantom Grid](https://github.com/evkir/phantom-grid) | Out-of-band interaction logging for authorized security assessments. |
| [Phantom Intel](https://github.com/evkir/phantom-intel) | CVE intelligence and NVD API integration. |
| [Reality Probe](https://github.com/evkir/reality-probe) | TLS analysis and diagnostics. |
| [Writeups](https://github.com/evkir/writeups) | Security laboratory notes and write-ups. |

## Professional practice

- [Hack The Box](https://app.hackthebox.com/users/3039943) — **Pro Hacker · Level 63**.
- PortSwigger Web Security Academy — 200+ completed labs, including Expert-level labs.
- Python, protocol analysis, automated testing, CI/CD, and evidence-driven security reporting.

My background in operations and business management also shapes how I communicate technical findings: what failed, why it matters, and what can be verified after a fix.

---

[MASec Lab](https://maseclab.com/) · [LinkedIn](https://www.linkedin.com/in/evgeny-kiryak/) · [ORCID](https://orcid.org/0009-0001-9871-2924) · [Hack The Box](https://app.hackthebox.com/users/3039943)
