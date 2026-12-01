# Third-party notice — Superpowers skills

This project reuses **skill content only** from
[obra/superpowers](https://github.com/obra/superpowers), pinned to release
`v7.0.2` / immutable commit
`22f0b463e7a5e579904dd6211a520321035526f7` (dated 2026-11-03).

- **Source:** <https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills>
- **License:** MIT — `Copyright (c) 2025 Jesse Vincent` (full text below).
- **Reused:** the ten skills listed in [ADAPTATIONS.md](ADAPTATIONS.md), installed
  at `.opencode/skills/<name>/SKILL.md` with their compatible supporting files.
  Bodies are preserved verbatim except for the mechanical and governance edits
  recorded in [ADAPTATIONS.md](ADAPTATIONS.md); a uniform project-adaptation header
  is added to each `SKILL.md`.
- **Not used:** the Superpowers **plugin** is neither installed, activated nor
  depended on. No plugin runtime, hooks, `.superpowers/` state, SDD ledger, todo
  machinery or local HTTP server is included. The decision to reuse skill content
  without the plugin is a fixed requirement of issue #38, not an open option.

## Attribution in the vendored files

Each adapted `SKILL.md` carries, immediately after its frontmatter, a
“Project adaptation — native OpenCode V2, no plugin” block that restates this
license/attribution pointer and the project rules that override any remaining
upstream wording. See [ADAPTATIONS.md](ADAPTATIONS.md) for the complete edit list.

## MIT License

MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
