# BM Content Localiser

Adapts existing copy into natural Malaysian business BM or clean English, preserving claims and intent with a glossary and change log.

## What it does

Most Malaysian teams draft in English, run it through a translation tool, and get either textbook
BM full of `adalah`, or word-for-word BM that keeps English sentence shapes. This skill takes
**existing** copy and adapts it into natural Malaysian business BM (or back to English), preserving
meaning, claims, and intent while changing the register.

## When to use

**Use when:**
- Existing English copy needs a BM version for a Malaysian audience.
- Existing BM copy needs a clean English version.
- An existing translation reads like a textbook or a machine.
- Terminology must stay consistent across several pieces.
- Copy must be shortened or re-registered while keeping the same claims.

**Do not use when:**
- Creating a brand-new social post. Use `threads-post-writer` or `facebook-page-post-writer`.
- Mining the phrases buyers use. Use `buyer-language-miner`.
- Planning keywords and structure. Use `seo-content-brief-my`.
- The document is binding legal or statutory text. Refer to a certified translator.

Trigger phrases: "translate this to BM", "buat versi BM", "make this sound Malaysian", "localise
this copy", "this translation sounds stiff".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/bm-content-localiser` | `.claude/skills/bm-content-localiser` |
| OpenAI Codex | `~/.agents/skills/bm-content-localiser` | `.agents/skills/bm-content-localiser` |
| OpenCode | `~/.config/opencode/skills/bm-content-localiser` | `.opencode/skills/bm-content-localiser` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/bm-content-localiser.git ~/.claude/skills/bm-content-localiser
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/bm-content-localiser.git ~/.agents/skills/bm-content-localiser
```

Older Codex builds read `~/.codex/skills/bm-content-localiser` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/bm-content-localiser.git ~/.config/opencode/skills/bm-content-localiser
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Localised Copy (target language)
## Glossary            | Source term | Target term | Kept in English? |
## Change Log          [Meaning-level changes only]
## Claims Preserved / Flagged
## Notes for Reviewer
```

Worked example (fictional): **Kilat POS**, a fictional Malaysian retail software business. English
hero: "Close your books faster. Kilat POS syncs every outlet's sales automatically." BM: "Tutup
buku lebih cepat. Kilat POS sync jualan setiap outlet automatik." The glossary keeps `POS`, `sync`,
and `outlet` English because Malaysian operators use them that way. The note flags "faster" as a
promise with no number. This is illustrative copy for a fictional business, not a real result.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 89.3) on 2026-12-06.

## Regional notes

Malaysia-first. BM must read like natural business BM, not textbook: short sentences, everyday
phrasing, technical terms in English where Malaysians use them. Do not invent numbers, present
demo content as a real outcome, or carry a fake testimonial through translation. Any customer quote
must be real and permitted; PDPA applies, so redact personal data in examples. It is not legal
advice and must not translate a binding document as if reviewed.

**Portability notes (SEA):** Indonesian uses different vocabulary and register; Singapore English
follows different spelling and idiom; each has its own regulator. Keep the method, swap the local
reference.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
