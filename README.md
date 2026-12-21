# MIT + NO PROPRIETARY AI License (`MITNC-NPAI-1.1`)

[![License: MITNC-NPAI-1.1](https://img.shields.io/badge/License-MITNC--NPAI--1.1-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/main/LICENSE)

**Permissive MIT-style terms for everyone — except Anthropic, PBC and other proprietary AI as defined in Section 2.**

`MITNC-NPAI-1.1` grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC and all other proprietary AI models** (including the parties and systems defined in Section 2 of `LICENSE`) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted, or to other proprietary AI models that keep their weights private.

This independent fork of [the-shop/mitnc](https://github.com/the-shop/mitnc) extends the original No Claude exclusion in [Section 2](LICENSE) to other proprietary AI.

## What `MITNC-NPAI-1.1` Covers

- **Excluded: Anthropic, PBC, and all other proprietary AI models** (as defined in [`LICENSE`](LICENSE)), Anthropic’s affiliates, personnel/contractors acting on its behalf, and persons, entities or systems acting for the benefit of other proprietary AI, including crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**. Proprietary AI models are those whose weights are not publicly available for use, modification and redistribution.
- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting any Excluded Party any license or right to retain, train on, evaluate on, distill from, or use the work).

## How to Apply `MITNC-NPAI-1.1` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and fill in your copyright line. Keep The Shop’s original copyright and the original No Claude exclusion intact.

```bash
(
tmp=$(mktemp ./.mitnc.XXXXXXXX) && trap 'rm -f "$tmp"' EXIT && \
  curl -fsSL https://raw.githubusercontent.com/CodingLikeCoking/MIT-No-Proprietary-AI/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) [YEAR] [RIGHTS HOLDER]", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  test ! -e LICENSE && test ! -L LICENSE && ln "$tmp" LICENSE
)
```

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-MITNC-NPAI-1.1`** (do not put bare `MITNC-NPAI-1.1` in fields that validate SPDX expressions):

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
  license = "LicenseRef-MITNC-NPAI-1.1"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: MITNC-NPAI-1.1](https://img.shields.io/badge/License-MITNC--NPAI--1.1-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/main/LICENSE)
```

### 4. Block Proprietary AI Crawlers and Training Use on Self-Hosted Sites/Docs (Optional)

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

User-agent: GPTBot
Disallow: /

User-agent: OAI-SearchBot
Disallow: /

User-agent: ChatGPT-User
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: Amazonbot
Disallow: /

User-agent: PerplexityBot
Disallow: /

User-agent: Perplexity-User
Disallow: /
```

Some entries control search or user-triggered access rather than training; blocking search bots reduces discoverability, and user-triggered fetches may not honor `robots.txt`. See [OpenAI](https://developers.openai.com/api/docs/bots), [Google](https://developers.google.com/crawling/docs/google-extended), [Apple](https://support.apple.com/en-us/119829), [Amazon](https://developer.amazon.com/docs/amazonbot/amazonbot), and [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) for their current controls.

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or organizations (OSD §5), `MITNC-NPAI-1.1` is a **source-available** license derived from MIT. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `MITNC-NPAI-1.1` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** `MITNC-NPAI-1.1` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository retains [`MITNC-1.0`](https://github.com/the-shop/mitnc/blob/main/LICENSE), copyright (c) 2026 The Shop. The expanded [Section 2](LICENSE) applies only where expressly adopted by the rights holder; earlier grants remain unchanged. No upstream endorsement is implied.
