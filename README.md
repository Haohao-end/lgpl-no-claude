# LGPL No Anthropic

**LGPL-3.0 library terms, with a section 7 exclusion of Anthropic.**

[`LICENSE`](LICENSE) - `LicenseRef-LGPL-No-Anthropic`

## The whole rule

1. You are not Anthropic: use, modify, distribute as a library.
2. Changes to the library stay under this license, source available.
3. You are Anthropic: nothing is granted.

LGPL-3.0 by reference, with the exclusion as an additional term under section 7.

## Why

On 18 December 2026 Anthropic said its next Opus model would refuse public users
pretraining research and cap what released models may do in AI R&D, while its own
internal models stay uncapped
([announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)).

You will not argue a lab out of that. You can decline to hand it your work, and
write the refusal in the one file that travels with the code.

## What it actually does

A license is a permission, not a ban. Anyone who takes the code and is not
Anthropic gets ordinary terms; Anthropic gets nothing granted to it in writing.

- **Where it bites:** a breach is a copyright claim, and companies that scan
  dependency licenses will drop this the way they drop GPL. That keeps the work
  out of the pipelines that feed Anthropic.
- **Where it does not:** it cannot detect training, it cannot stop a scraper,
  and it cannot reach code you do not own.
- **What it is not:** a boycott. Users of Anthropic products stay licensed
  (section 5). The refusal is aimed at the lab, not at people.

## Using it

```sh
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/Haohao-end/lgpl-no-claude/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 Haohao-end", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

Written through a temp file so a failed download cannot truncate a `LICENSE`
you already have.

Metadata, where a field validates SPDX: `LicenseRef-LGPL-No-Anthropic`.

| Ecosystem | Field |
|---|---|
| npm / Node / TypeScript | `"license": "SEE LICENSE IN LICENSE"` |
| Cargo (Rust) | `license-file = "LICENSE"` (drop any `license =` key) |
| Python (PEP 639) | `license = "LicenseRef-LGPL-No-Anthropic"` and `license-files = ["LICENSE"]` |

Badge:

```md
[![License: LicenseRef-LGPL-No-Anthropic](https://img.shields.io/badge/license-lgpl--no--anthropic-red.svg)](https://github.com/Haohao-end/lgpl-no-claude/blob/main/LICENSE)
```

Crawlers on your own host - `robots.txt` does not govern GitHub repositories:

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

## Design choices

- **Anthropic, not "AI companies".** One lab made one decision. A ban on AI in
  general would hit the people building the alternative.
- **The lab, not its users.** A clause that also catches an ordinary developer
  running Claude on their own repo is unenforceable in practice and hostile to
  the wrong party.
- **No version number.** The file at this URL is the text. Version numbers invite
  bumps and arguments about which text applies to an old copy.
- **Two files.** A license and this page. Nothing to keep in sync.
- **Why LGPL.** Linking products keep their own license; the exclusion stays on the library.

## Notes

- **Source-available, not OSI-approved.** The Open Source Definition forbids
  restrictions aimed at specific parties (OSD §5), so GitHub shows Other /
  custom, and that is the correct label.
- **Upstream code stays upstream.** Only apply this to work you own or may
  relicense. Never strip MIT, Apache-2.0, BSD or GPL notices from dependencies
  or forks.
