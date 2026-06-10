# adhd-filter

> A Claude skill that reformats **any notes, doc, or pasted conversation** into a lossless, ADHD-friendly structure that never changes a single fact.

It restructures the *presentation* of your notes (BLUF, callouts, chunking, a Thoughts to Ponder section) while guaranteeing that every equation, definition, and nuance survives verbatim. The information is identical. Only the layout changes.

---

## The promise: lossless

This skill **never paraphrases, removes, or invents** content. It runs a preservation checklist on every file before writing — equation count, definition count, section count, and per-section element count all have to match the original. If it can't quote something directly, it won't add a callout for it.

---

## Before → After

**Before** (a wall of text):

```markdown
# Epsilon-Delta Definition

A limit describes the value a function approaches. For every epsilon greater
than zero there exists a delta greater than zero such that whenever the
distance from x to a is less than delta, the distance from f(x) to L is less
than epsilon. This is the rigorous foundation of continuity.
```

**After** (`/adhd-filter`):

```markdown
> [!BLUF] Bottom Line
> A limit is pinned down precisely: for any tolerance epsilon, you can find a
> closeness delta that keeps f(x) within it.

# Epsilon-Delta Definition
**Load:** ~1 min · 1 concept · 0 equations

**A limit describes the value a function approaches.** For every epsilon
greater than zero there exists a delta greater than zero such that whenever
the distance from x to a is less than delta, the distance from f(x) to L is
less than epsilon.

> [!KEY] Rigorous foundation
> This is the rigorous foundation of continuity.

---

## Thoughts to Ponder
1. What's really being pinned down when we say "for every epsilon, there's a delta"?
2. What would change if delta didn't depend on epsilon?
```

Same facts. Easier to land.

---

## Install

You'll use this in one of two places. Pick yours.

### Option A — Claude Code (the terminal)

**Before you start:** you need [Claude Code](https://claude.com/claude-code) and [git](https://git-scm.com/downloads) installed.

Paste these three lines into your terminal (Terminal on Mac, PowerShell on Windows), one at a time:

```bash
git clone https://github.com/dclnt/adhd-filter ./adhd-filter
claude plugin marketplace add ./adhd-filter
claude plugin install adhd-filter@adhd-filter
```

Then restart Claude Code (close it and open it again) and invoke with `/adhd-filter`.

To remove later: `claude plugin disable adhd-filter`

### Option B — Claude.ai (the chat in your browser)

Works on Pro, Max, Team, or Enterprise plans with code execution turned on.

1. Download this repo as a zip (green **Code** button → **Download ZIP**) and unzip it.
2. Inside, zip up just the `skills/adhd-filter` folder.
3. In Claude.ai, open **Settings → Features** and upload that zip as a custom skill.
4. Start a chat, paste any text or notes, and ask Claude to "adhd-filter this."

---

## Usage

| Command | What it does |
|---|---|
| `/adhd-filter notes/calculus.md` | Filter one file (overwrites in place) |
| `/adhd-filter notes/*.md` | Filter every matching file not already done |
| `/adhd-filter notes/` | Filter every `.md` in a directory |
| `/adhd-filter` + pasted text | Format the pasted text inline, no file written |

Filtered files get `adhd_filtered: true` in their frontmatter and are skipped on re-runs. Pass `--force` to redo them.

---

## What it adds

| Element | Purpose |
|---|---|
| `[!BLUF]` callout | The bottom line, up top |
| **Load** estimate | Read time + concept/equation count |
| Table of contents | Auto-added when a doc has 4+ sections |
| `[!KEY]` / `[!CAUTION]` / `[!TIP]` / `[!INSIGHT]` | Navigational anchors for facts, gotchas, tips, and connections |
| Bolded lead sentences | Fast scanning |
| Paragraph chunking + list→table | Less visual density |
| `## Thoughts to Ponder` | 3–5 curiosity prompts, all answerable from the content |

---

## What it never does

- Change, remove, or paraphrase any information
- Add facts, interpretations, or analysis not in the source
- Alter math/LaTeX notation
- Alter links or cross-references
- Touch frontmatter beyond adding `adhd_filtered` and `adhd_filtered_at`

---

## License

MIT — see [LICENSE](LICENSE).
