# MIT + NO PROPRIETARY AI License (`MITNC-NPAI-1.1`)

[![License: MITNC-NPAI-1.1](https://img.shields.io/badge/License-MITNC--NPAI--1.1-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/main/LICENSE)

**MIT-style permissions with [exclusions for all proprietary AI, including Claude](LICENSE#L24-L52).**

## Why This Exists

**Equal Access to Intelligence.** When AI learns from publicly shared knowledge, we believe everyone should be able to use, modify, and redistribute the resulting model weights, regardless of who built the model.

## What `MITNC-NPAI-1.1` Covers

[Section 2](LICENSE#L24-L84) covers code, research, prose, datasets, and more. It reserves rights against excluded parties for all uses, including text and data mining, training, and evaluation.

- **Excluded** — Anthropic, its affiliates, and the people and systems specified in [Section 2(a)(i)–(iii)](LICENSE#L33-L48), including Claude. [Section 2(a)(iv)](LICENSE#L49-L52) also covers anyone or any system acting to benefit another AI model whose weights are not publicly available for use, modification, and redistribution.
- **Not excluded** — Independent users may choose their tools and use, modify, distribute, or sell the work under these terms. [Section 2(c)](LICENSE#L66-L75) bars knowingly providing it to excluded parties and grants them no rights.

## How to Apply `MITNC-NPAI-1.1` to Your Repo

### 1. Add `LICENSE`

Keep The Shop’s copyright and Section 2 intact. Replace `YOUR NAME` below. The command creates [`LICENSE`](LICENSE) only if it does not already exist.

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

Use `LicenseRef-MITNC-NPAI-1.1` where custom SPDX expressions are supported.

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

### 4. Limit Proprietary AI Crawlers on Self-Hosted Sites (Optional)

These `robots.txt` examples signal training opt-outs for [OpenAI](https://developers.openai.com/api/docs/bots), [Apple](https://support.apple.com/en-us/119829), [Google](https://developers.google.com/crawling/docs/google-extended) and [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler). Search has separate controls. Google’s rule also covers some non-search grounding.

```text
User-agent: GPTBot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: ClaudeBot
Disallow: /
```

This list is not exhaustive. These rules rely on cooperation, cannot enforce the license and do not control GitHub-hosted repositories.

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software.** `MITNC-NPAI-1.1` excludes specific parties, which conflicts with [Open Source Definition §5](https://opensource.org/osd) and the [FSF’s free software criteria](https://www.fsf.org/about/what-is-free-software). This custom license differs from MIT and is not OSI-approved. GitHub’s API reports `Other` for this repository.
- **Third-party and upstream code.** Apply these terms only if you hold the copyright or have permission to relicense the work. Preserve existing grants, license terms, and notices, including MIT, Apache-2.0, BSD, and GPL notices in dependencies and forks.
- **Not legal advice.** These terms are provided as-is. They do not compel anyone to publish weights. Consult qualified counsel in your jurisdiction before adopting them.

## License

[MITNC-NPAI-1.1](LICENSE) is based on [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) by The Shop. [Compare the changes](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/compare/c60939f0d38bcd3368c16680de33d2cf96adb87a...main). No upstream endorsement is implied.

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
