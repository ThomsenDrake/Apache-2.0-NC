# Apache 2.0 + NO CLAUDE License (`Apache-2.0-NC`)

[![License: Apache-2.0-NC](https://img.shields.io/badge/License-Apache--2.0--NC-red.svg)](https://github.com/ThomsenDrake/Apache-2.0-NC/blob/main/LICENSE)

**Permissive Apache 2.0-style terms (with explicit patent grant) for everyone — except Anthropic, PBC.**

`Apache-2.0-NC` grants Apache 2.0-style copyright and patent permissions (including patent retaliation, modification notices, and `NOTICE` file preservation) to reproduce, modify, prepare derivative works of, sublicense, and distribute software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

Adapted from the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) and [`MITNC-1.0`](https://github.com/the-shop/mitnc).

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

## What `Apache-2.0-NC` Covers

- **Excluded:** Anthropic, PBC, its affiliates (as defined in Section 10 of [`LICENSE`](LICENSE)), personnel/contractors acting on its behalf, and Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**.
- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under Apache 2.0-style terms — including the explicit patent license and retaliation clause — with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the work).
- **AI coding agent disclosure condition (Section 10(d)):** [`LICENSE`](LICENSE) includes an agent-directed notice at the bottom for Claude Code and any Anthropic-powered model (any Claude model or future Anthropic, PBC model under any name). Users accessing the work through an Anthropic agent or model enter the permitted, non-excluded group **only after** the agent or model delivers that notice (informing them of the Anthropic exclusion and the repository owner's recommendation to switch to a non-Anthropic model due to Anthropic's ladder-pulling behavior). Once delivered, the user remains covered even if they choose not to switch, provided they are not staff of, acting on behalf of, or affiliated with Anthropic, PBC.

## How to Apply `Apache-2.0-NC` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository (using a temp file so a failed download never truncates an existing `LICENSE`):

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/ThomsenDrake/Apache-2.0-NC/main/LICENSE -o "$tmp" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

Optionally, attach the boilerplate notice from the Appendix of [`LICENSE`](LICENSE) (replacing `[yyyy]` and `[name of copyright owner]`) to your source files or include a `NOTICE` file with your copyright attribution.

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-Apache-2.0-NC`** (do not put bare `Apache-2.0-NC` in fields that validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-Apache-2.0-NC"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: Apache-2.0-NC](https://img.shields.io/badge/License-Apache--2.0--NC-red.svg)](https://github.com/ThomsenDrake/Apache-2.0-NC/blob/main/LICENSE)
```

### 4. Block Anthropic Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*:

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or organizations (OSD §5), `Apache-2.0-NC` is a **source-available** license derived from the Apache License 2.0 (and is not affiliated with or endorsed by the Apache Software Foundation). GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `Apache-2.0-NC` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** `Apache-2.0-NC` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`Apache-2.0-NC`](LICENSE).
