## Acoplum

Open-source organization building deterministic, local-first guardrails and auditable developer tools for coding agents and AI workflows. Everything we publish is self-hosted, verifiable by tests, and released under permissive open-source licenses with no paid editions or hosted commercial services.

### Flagship Open-Source Tools (2027)

| Repository | What it does | Quickstart | Runtime & License |
|---|---|---|---|
| **[BurnFuse](https://github.com/acoplum/burnfuse)** | Local spend circuit-breaker and `.env`/secret/PII egress redactor proxy for coding agents (Anthropic, OpenAI, Gemini, local upstreams) — loop breaker, atomic hard budget caps, live TUI kill switch, and SHA-256 JSONL receipts | `npx github:acoplum/burnfuse` | Node 20+ · Apache-2.0 + DCO |
| **[SlopVet](https://github.com/acoplum/slopvet)** | Deterministic (`<1s`, zero-LLM) CLI, GitHub Action (SARIF), pre-commit hook & MCP server catching AI PR slop (tautological tests, silent catches, `@ts-ignore`, synthetic prose, hidden Unicode) and stamping verifiable test-proof receipts | `uses: acoplum/slopvet@v0` · `uvx --from git+https://github.com/acoplum/slopvet@v0.1.0 slopvet` | Python 3.10+ · Apache-2.0 + DCO |

### Reference Specs & Regional/Archived Tools

| Repository | Scope & Status | License |
|---|---|---|
| **[spec-registro-decisao](https://github.com/acoplum/spec-registro-decisao)** | Reference specification: canonical JSON Schema 2020-12 format and zero-dependency Python stdlib validator (7 verifiable invariants) for automated decision records (`v0.1`) | Apache-2.0 |
| **[fatuus](https://github.com/acoplum/fatuus)** | Regional/frozen PT-BR editorial slop detector & agentic rewriter — kept stable for PT-BR editorial use while its deterministic Layer 0 evolved into **[SlopVet](https://github.com/acoplum/slopvet)** | Apache-2.0 |

### Principles

- **Local-first & self-hosted:** tools run on your own machine or CI infrastructure with no usage caps, no mandatory telemetry, no paid editions, and no hosted commercial services.
- **Deterministic & verifiable:** core guardrails execute locally without LLM calls or API keys, backed by executable validators, test suites, and SHA-256 / Ed25519 receipts rather than marketing claims.
- **Explicit limitations:** each repository documents what it cannot prove — `BurnFuse` redacts `.env*` secrets and known patterns rather than arbitrary unstructured strings; `SlopVet` removes mechanically detectable AI defects rather than proving business correctness; `spec-registro-decisao` records inputs, outputs, and versions without auditing model fairness or fabricating feature weights when `attribution_method` is `none`.
- **Permissive licensing:** flagship developer tools (`BurnFuse`, `SlopVet`) and reference specs are licensed under **Apache-2.0**.

### Contributing

Issues, specification reviews, and pull requests are welcome across our public repositories:

- **`BurnFuse` & `SlopVet`:** contributions use **Apache-2.0 + DCO** (`git commit -s`, no CLA required).
- **Reference/regional repos (`spec-registro-decisao`, `fatuus`):** first-time pull requests trigger an automated CLA check — accept by commenting `Li e aceito o CLA da Acoplum` on the pull request thread.

Brazil · [acoplum.com](https://acoplum.com) · contato@acoplum.com
