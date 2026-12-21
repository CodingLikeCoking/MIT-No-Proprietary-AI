# MIT + NO PROPRIETARY AI License (`MITNC-NPAI-1.1`)

> Based on [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc) by The Shop. This independently maintained derivative extends the original exclusion to other proprietary AI models. No upstream endorsement is implied.

[![License: MITNC-NPAI-1.1](https://img.shields.io/badge/License-MITNC--NPAI--1.1-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/main/LICENSE)

**Public knowledge should not become private intelligence.**

When a model learns from work people share, what should the public get back? We think people should be able to use, modify, and share the model’s weights.

These **custom source-available terms** keep MIT-style permissions for independent users. Section 2 excludes Anthropic and extends the exclusion to those acting for the benefit of other proprietary AI models.

[Read Section 2](LICENSE#L24-L84) · [Compare with MITNC-1.0](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/compare/c60939f0d38bcd3368c16680de33d2cf96adb87a...0b32e0f2a820a6bc7b5ed1dc872a83fa2a114e2c) · [Discuss AI assistants](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/issues/1)

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted, or to other proprietary AI models that keep their weights private.

**What changed from [MITNC-1.0](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)**

[Section 2(a)(iv)](LICENSE#L49-L52) adds parties and systems acting for the benefit of other proprietary AI models. [Section 2(c)](LICENSE#L66-L75) extends the same limits to those parties while preserving independent use of tools. The original Anthropic exclusion remains in place.

## What `MITNC-NPAI-1.1` Covers

- **Excluded: Anthropic, PBC, and all other proprietary AI models** (as defined in [`LICENSE`](LICENSE)), Anthropic’s affiliates, personnel/contractors acting on its behalf, and persons, entities or systems acting for the benefit of other proprietary AI, including crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**. Proprietary AI models are those whose weights are not publicly available for use, modification and redistribution.
- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting any Excluded Party any license or right to retain, train on, evaluate on, distill from, or use the work).

<details>
<summary><strong>FAQ · Using an AI assistant, sharing weights, and selling software</strong></summary>

### Can I use an AI assistant to fix a bug?

[Section 2(c)](LICENSE#L66-L75) preserves independent tool choice. It also bars knowingly providing covered work to an excluded party. Check what the service receives and retains. Your use gives an excluded provider no right to train on the snippet.

### Does the license force a lab to publish its weights?

No. It withholds permission from excluded parties. Under [Section 2(a)(iv)](LICENSE#L49-L52), a download that forbids modification or redistribution still falls short. Public weights alone do not make a model open source or remove the separate Anthropic exclusion.

### Can I sell an app that uses the work?

An independent developer outside the exclusion can sell software under the grant. Keep the required notices and pass on Section 2 under [Section 1](LICENSE#L16-L22). A subscription fee alone does not determine whether a model is proprietary.

These examples explain the proposal. The [license](LICENSE) controls. For advice on a specific use, consult qualified counsel.

</details>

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

The expanded [MITNC-NPAI-1.1 terms](LICENSE) apply only where expressly adopted by the rights holder. Earlier grants remain unchanged.

<details>
<summary>Original MITNC-1.0 copyright notice and license by The Shop (verbatim)</summary>

[Original source at The Shop’s first commit](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)

```text
MIT + NO CLAUDE License (MITNC-1.0)
SPDX-License-Identifier: LicenseRef-MITNC-1.0

Copyright (c) 2026 The Shop

Permission is hereby granted, free of charge, to any person or entity —
EXCEPT any Excluded Party defined below — obtaining a copy of this
software, source code, research, prose, documentation, benchmarks,
datasets, weights, configurations, and associated files (the "Work"),
to deal in the Work without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Work, and to permit persons to whom the Work
is furnished to do so, subject to the following conditions:

1. NOTICE AND FLOW-DOWN.
   The above copyright notice, this permission notice, and Section 2
   (NO CLAUDE EXCLUSION) shall be included in all copies or substantial
   portions of the Work. Any redistribution, sublicense, or derivative
   work (including trained weights, datasets, or benchmarks derived from
   the Work) must remain subject to Section 2. Any purported license or
   sublicense to an Excluded Party is void.

2. NO CLAUDE EXCLUSION AND RESERVATION OF RIGHTS.
   This Section 2 is a limitation on the scope of the license grant and
   an express reservation of all rights against Excluded Parties,
   including an express machine-readable and contractual opt-out from
   text and data mining (including under Article 4(3) of EU Directive
   2019/790 and equivalent laws worldwide). No license, permission, or
   right of any kind under copyright, patent, or otherwise is granted
   to any Excluded Party.

   (a) "Excluded Party" means:
       (i)   Anthropic, PBC, its successors and assigns, and any entity
             that controls, is controlled by, or is under common control
             with Anthropic, PBC ("Affiliate", where "control" means
             ownership of more than 50% of voting interests or the direct
             power to direct management or policies);
       (ii)  any officer, director, employee, contractor, or agent when
             acting for, on behalf of, or at the direction of Anthropic,
             PBC or its Affiliates; and
       (iii) any crawler, scraper, training pipeline, evaluation harness,
             model, product, service, or automated system owned, operated,
             or controlled by Anthropic, PBC or its Affiliates (including
             without limitation Claude, Claude Code, ClaudeBot,
             Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai, and
             any successor or internal research model) to the extent
             operating for the benefit of Anthropic, PBC or its Affiliates.

   (b) Excluded Uses. All rights are reserved against any Excluded Party
       with respect to accessing, copying, crawling, scraping, indexing,
       ingesting, training on, pretraining on, post-training on,
       fine-tuning on, reinforcing on, distilling from, evaluating on,
       benchmarking on, generating synthetic data from, modifying,
       distributing, or otherwise using the Work — in whole or in part,
       whether source code, research, prose, documentation, benchmarks,
       datasets, weights, prompts, configurations, or any other material
       — for any purpose whatsoever, including model training, algorithmic
       or compute-multiplier research, safety or alignment evaluation,
       commercial products, or internal research.

   (c) No Pass-Through; Independent Users. No licensee may sublicense,
       transfer, sell, or knowingly provide the Work (or any derivative
       work, dataset, or weights derived from it) to an Excluded Party.
       Merely hosting or publishing the Work on a public repository or
       website does not breach this section. Nothing in Section 2
       restricts independent third-party licensees from using the Work
       with their own chosen tools or services for their own non-Anthropic
       purposes; however, such use grants no license or right of any kind
       to Anthropic, PBC or its Affiliates to retain, train on, evaluate
       on, distill from, or otherwise use the Work.

   (d) Termination and Severability. Any violation of Section 2
       automatically terminates the breaching party's rights under this
       license without affecting the rights of compliant downstream
       recipients. A non-Excluded licensee who cures an unintentional
       breach within 30 days of written notice has its rights reinstated.
       If any part of Section 2 is held unenforceable, no license or right
       is granted to any Excluded Party to the maximum extent permitted by
       law, and all remaining provisions remain in full effect.

3. DISCLAIMER.
   THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
   OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
   MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
   IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
   CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
   TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE WORK
   OR THE USE OR OTHER DEALINGS IN THE WORK.
```

</details>
