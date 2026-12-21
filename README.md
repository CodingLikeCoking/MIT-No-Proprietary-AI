# MIT + NO PROPRIETARY AI License (`MITNC-NPAI-1.0`)

[![License: MITNC-NPAI-1.0](https://img.shields.io/badge/License-MITNC--NPAI--1.0-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI-Fork/blob/main/LICENSE)

**Permissive MIT-style terms for everyone — except Anthropic, PBC and proprietary AI training as defined in Section 4.**

`MITNC-1.0` grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

This independent fork of [the-shop/mitnc](https://github.com/the-shop/mitnc) retains the No Claude exclusion and adds [Section 4](LICENSE#L90) for proprietary AI.

## What `MITNC-NPAI-1.0` Covers

- **Excluded:** Anthropic, PBC, its affiliates (as defined in [`LICENSE`](LICENSE)), personnel/contractors acting on its behalf, and Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**. Section 4 also excludes training on covered work for models whose weights stay private when deployed or shared.
- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the work).

## How to Apply `MITNC-NPAI-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and fill in your copyright line in Section 4 only. Keep The Shop’s original copyright and Sections 1–3 intact.

```bash
(
tmp=$(mktemp ./.mitnc.XXXXXXXX) && trap 'rm -f "$tmp"' EXIT && \
  curl -fsSL https://raw.githubusercontent.com/CodingLikeCoking/MIT-No-Proprietary-AI-Fork/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) [YEAR] [RIGHTS HOLDER]", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  test ! -e LICENSE && test ! -L LICENSE && ln "$tmp" LICENSE
)
```

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-MITNC-NPAI-1.0`** (do not put bare `MITNC-NPAI-1.0` in fields that validate SPDX expressions):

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
  license = "LicenseRef-MITNC-NPAI-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: MITNC-NPAI-1.0](https://img.shields.io/badge/License-MITNC--NPAI--1.0-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI-Fork/blob/main/LICENSE)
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

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or organizations (OSD §5), `MITNC-NPAI-1.0` is a **source-available** license derived from MIT. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `MITNC-NPAI-1.0` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** `MITNC-NPAI-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository retains [`MITNC-1.0`](https://github.com/the-shop/mitnc/blob/main/LICENSE), copyright (c) 2026 The Shop. The [additional condition](LICENSE#L90) applies only where expressly adopted by the rights holder. No upstream endorsement is implied.
