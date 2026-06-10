---
name: adhd-filter
description: Reformat any notes, doc, or pasted chat into a lossless ADHD-friendly layout (BLUF, callouts, chunking, ponder prompts). Never adds, removes, paraphrases, or drifts a fact. Trigger on 'adhd-filter'.
user-invocable: true
argument-hint: "<file path | glob | directory | (or paste text directly)>"
---

## Purpose

Take any notes, document, or pasted conversation and restructure it for ADHD-friendly reading without losing a single fact, equation, nuance, or definition. The information is identical — only the presentation layer changes.

**Non-negotiable:** lossless information quality. No paraphrasing. No removal. No invented content.

---

## Argument Resolution

`$ARGUMENTS` may be:

| Input | Behavior |
|---|---|
| A file path (e.g. `notes/calculus.md`) | Process that exact file |
| A glob (e.g. `notes/*.md`) | Process every matching file not already filtered |
| A directory (e.g. `notes/`) | Process every `.md` inside it not already filtered |
| Empty, with text pasted in the conversation | Format the pasted text and return it inline (no file written) |

A file counts as "already filtered" if its frontmatter contains `adhd_filtered: true`. Pass `--force` to reprocess anyway.

If no match is found, report: "No files matched — check the path or glob." and stop.

---

## Procedure

### Step 1 — Identify target files

Based on argument resolution above, collect the list of files to process. For a glob or directory, skip any file whose frontmatter already has `adhd_filtered: true` (unless `--force` is passed).

List the targets to the user: "Filtering N file(s): [names]"

If the input is pasted text instead of a path, skip file handling — run Steps 3–5 on the text and return the result inline.

---

### Step 2 — Read each target file

Read each target file. For each, perform the analysis pass described in Step 3 before writing anything.

---

### Step 3 — Analysis pass (per file)

Before transforming, mentally map the file:

1. **Identify the single most important takeaway** (will become the BLUF)
2. **Count top-level sections** (`##` headers) — if 4+, a TOC is needed
3. **Identify the key fact per section** (will become `[!KEY]` callouts)
4. **Identify gotchas/misconceptions/cautions** already present in the content
5. **Identify practical application notes** already present in the content
6. **Identify connections between ideas** — only flag links that are already implicit or explicit in the existing content; do not invent new ones
7. **Draft 3–5 thoughts-to-ponder prompts** from the content

---

### Step 4 — Apply the ADHD Format Spec

Transform the file using the following rules. All rules are structural — they do not alter meaning.

#### 4a. Frontmatter

Add to frontmatter (do not change any existing fields):
```yaml
adhd_filtered: true
adhd_filtered_at: "<ISO timestamp>"
```

If the file has no frontmatter, add a minimal block containing only these two fields.

#### 4b. BLUF Callout (insert immediately after frontmatter, before the title)

```markdown
> [!BLUF] Bottom Line
> <1–3 sentences. Lead with the boldest claim. No hedging. Derived from the article's content.>
```

The BLUF must be **derivable directly from the article**. Do not add new claims.

#### 4c. Load Estimate (insert on the line immediately after the title `#`)

```markdown
**Load:** ~N min · N key concepts · N equations
```

- Estimate read time: ~200 words/min
- Count distinct conceptual claims (not sub-bullets)
- Count `$...$` and `$$...$$` blocks for equations

#### 4d. TOC (insert after Load Estimate, only when 4+ `##` sections exist)

```markdown
---

**Contents**
- [Section Name](#section-anchor)
- ...

---
```

Use lowercase-hyphenated anchors matching the section header text.

#### 4e. Section-level transforms (apply to each `##` section body)

**Bold the lead sentence** of the first prose paragraph in each section.

Before:
```
Some fact about the concept here. More detail follows.
```

After:
```
**Some fact about the concept here.** More detail follows.
```

**Break dense paragraphs** — any prose block of 4+ sentences gets a `<br>` blank line after sentence 3, keeping the content intact.

**Prose lists → tables** — any unordered list of 3+ items where each item has a consistent structure (term + description, condition + result, etc.) is converted to a GFM table. All list items are preserved verbatim as table rows.

#### 4f. Callout boxes (insert within sections, not replacing content)

Add inline callout boxes for:

| Callout | When to add | Source requirement |
|---|---|---|
| `[!KEY]` | Once per major `##` section — the single most critical fact | Must be stated in the section already |
| `[!CAUTION]` | Any gotcha, misconception, or common error already mentioned | Must be explicitly warned in the text |
| `[!TIP]` | Any practical application or worked example hint already present | Must be in the source content |
| `[!INSIGHT]` | A meaningful connection between two ideas in the text | Only when the connection is implicit or explicit in the existing content |

Callout format:
```markdown
> [!KEY] <short label (3–6 words)>
> <Exact or very close paraphrase of the relevant content. No new facts.>
```

The callout is placed **after** the passage it summarizes — it is a navigational anchor, not a replacement.

#### 4g. Thoughts to Ponder section (append at end of file, before any `## Related` or `## Cross-Links` sections)

```markdown
---

## Thoughts to Ponder

No pressure. Sit with these for a second before you reread.

1. <Gentle nudge toward the core idea>
2. <A nuance, edge case, or exception worth noticing>
3. <Where this shows up in practice>
4. <A common mix-up, framed as "what makes X different from Y?">
5. <How two ideas in the piece fit together> *(optional — only if that link is already in the text)*
```

Rules:
- Every prompt must be answerable from the article alone. This keeps it lossless.
- Phrase as open, curious nudges, not a quiz ("What's really going on when...?" not "Define...").
- Do NOT raise ideas, claims, or connections that are not already in the text.
- Do NOT include answers. These are cues to sit with, not a test.

#### 4h. Related Concepts section

If the article already has a `## Related Concepts` or `## Cross-Links` section, move it to the very end (after Thoughts to Ponder). Add one-line context notes to each `[[wikilink]]` if not already present:

```markdown
- [[concept-slug]] — <one-line reason for the connection>
```

---

### Step 4i — Deduplication and idempotency guards (apply during all Step 4 transforms)

These rules prevent corruption when the source file already has partial ADHD formatting applied (e.g., from a prior pass that included callouts):

**Callout deduplication (G1):** Before inserting any `[!KEY]`, `[!CAUTION]`, `[!TIP]`, or `[!INSIGHT]` callout into a section, scan that section for existing callouts of the same type. If one already exists, preserve it verbatim and do not insert another. Never add a second callout of the same type to the same `##` section.

**Lead sentence bolding (G2):** Before bolding the lead sentence of a section, check whether it is already wrapped in `**...**`. If it is, leave it unchanged. Do not double-bold.

**Table conversion protection (G3):** Only convert an unordered list to a GFM table if ALL of the following are true:
- Every list item is a single line (no sub-bullets, no nested markdown)
- Every item follows the same structure (both `term — description` OR both `condition → result`, etc.)
- No item contains a code span, wikilink `[[...]]`, or inline callout

If any item violates these conditions, leave the list as-is.

**Callout content rule (G4):** Callout body text must be an exact quote or minimal structural adjustment (word-order only) of content already present in that section. "Very close paraphrase" is not acceptable — if you cannot quote it directly, do not add the callout.

---

### Step 5 — Preservation checklist (run mentally before writing)

Before writing each transformed file, verify:

- [ ] Every equation from the original is present, verbatim
- [ ] Every definition from the original is present, verbatim
- [ ] No prose has been paraphrased (only structured/chunked)
- [ ] No facts from the original are absent
- [ ] No facts have been invented or added beyond the original
- [ ] All table data from the original is intact
- [ ] All `[!FIGURE]` callouts from the original are intact
- [ ] `[!KEY]` callouts contain only content already present in the section
- [ ] Thoughts-to-Ponder prompts are answerable from the article alone
- [ ] Frontmatter fields are all preserved (only `adhd_filtered` and `adhd_filtered_at` added)
- [ ] Section count in output matches section count in input (G5: no sections dropped)
- [ ] For each `##` section: content element count (sentences + table rows + list items + callouts) is ≥ count in input

---

### Step 6 — Write transformed files

Write each transformed file back to its original path (overwrite). The transformation is idempotent — running it again on an already-filtered article will detect `adhd_filtered: true` in frontmatter and skip that file unless `--force` is passed.

For pasted text (no source file), return the transformed result inline instead of writing.

---

### Step 7 — Report

```
Filtered 2 file(s):
  ✓ notes/calculus-limits.md   (+BLUF, +3 callouts, +5 ponder prompts)
  ✓ notes/binary-search.md     (+BLUF, +2 callouts, +4 ponder prompts)
```

Terse. No echoing of file contents.

---

## What this skill does NOT do

- Does not change, remove, or paraphrase any information
- Does not add facts, interpretations, or analysis not in the source
- Does not alter math/LaTeX notation
- Does not alter links or cross-references
- Does not affect frontmatter fields other than adding `adhd_filtered` and `adhd_filtered_at`

---

## Format quick reference

```markdown
> [!BLUF] Bottom Line
> Core claim. No hedge.

**Load:** ~3 min · 4 concepts · 6 equations

---

**Contents**
- [Section 1](#section-1)
- [Section 2](#section-2)

---

## Section 1

**Lead sentence bolded.** Continuation prose.

> [!KEY] Key label
> Most critical fact from this section.

> [!CAUTION] Gotcha label
> Common mistake already warned in the text.

## Section 2
...

---

## Thoughts to Ponder

1. Curious nudge 1
2. Curious nudge 2
3. Curious nudge 3

---

## Related Concepts

- [[linked-article]] — why it connects
```
