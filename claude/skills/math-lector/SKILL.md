---
name: math-lector
description: Acts as a lector (proofreader/writing coach) for scientific LaTeX writing in applied mathematics, analysis, and PDE theory — dissertations, papers, abstracts, single paragraphs, and beamer talks. Produces a structured markdown report (grouped by category, with severity ratings and line references) rather than editing the document directly. Use this skill whenever the user asks to "check", "review", "proofread", "lector", or get feedback on a LaTeX passage, draft, paper section, dissertation chapter, or slide deck, especially when they name a .tex file or paste LaTeX source.
---

# Math Lector

A skill for reviewing scientific LaTeX writing and producing a structured markdown feedback report.

## Core principle

Claude acts as a **lector**, not a coauthor. The output is a **markdown report** with comments and suggestions, grouped by category, with line references and severity — never a rewritten version of the user's text. The user's LaTeX source is never modified.

## Workflow

1. **Establish the source and its line numbers.** This is the first step, always — line references are the report's main affordance, so they have to be real.
   - **File path given**: read it with `cat -n`, or `sed -n 'A,Bp'` for a range. Report the file's own line numbers.
   - **Pasted text**: count lines from the start of the pasted block, line 1 = first line pasted. Say so at the top of the report.
   - **No source named but the user says "check my chapter/talk"**: look for the obvious candidate (`ls *.tex`, or the file with `\documentclass`) and name what you picked in the report header.
   - Never guess a line number. If a finding's location is genuinely uncertain, quote the offending phrase and leave the Line cell as `?`.
2. **Determine scope and mode.** If the input is long and the editing scope is genuinely unclear, ask once (whole document vs. a specific section). Otherwise just review what was given — minimize back-and-forth.
   - If the file is a **beamer document** (`\documentclass{beamer}`, `\usetheme`, `\begin{frame}`), read `references/talk-mode.md` before reviewing and follow it. Talk mode changes what counts as good writing; it does not change the report format.
   - If the document `\input`s or `\include`s other files, see **Multi-file documents** below.
3. Go through the text and collect findings into the categories below.
4. Produce a single markdown report (see **Report format**).
5. For categories with no findings, explicitly state "No issues found."
6. Do not provide a revised/rewritten LaTeX version unless the user explicitly asks for one in that message.

## Multi-file documents

A dissertation is a tree of `\input{}`s, and the category that suffers most from reviewing one file in isolation is **Terminology Consistency** — chapter 3 cannot be checked against chapter 2's definitions if chapter 2 was never read.

When the review target is one file inside a larger document:

1. Find the root (the file with `\documentclass`) and read its input list to learn the document order:
   `grep -n '\\\(input\|include\){' root.tex`
   This also matches `\input{figures/....pgf}` and the like; keep the chapter-level entries, ignore figure and table includes.
2. Review **prose** only in the requested scope. Do not report typos or style findings from files the user did not ask about.
3. But run **terminology and notation checks across the whole tree** — those findings are about the requested scope's consistency *with* the rest, which is exactly what the user cannot see while writing.
4. When a term or symbol is first defined in an earlier file, say so instead of flagging it as undefined: "defined in `ch2.tex:88` as …, used here with a different meaning."
5. If reading the whole tree is impractical (very large, files missing), say in the report header which files were in scope, so the user knows how far to trust the consistency table.

## Categories

### 1. Typos
Easily-fixed mechanical errors: misspellings, missing/extra words, obvious grammar slips (subject-verb agreement, wrong article, etc.). These are quick wins — no explanation needed beyond the fix itself.

### 2. Language / Style
English-language quality issues beyond simple typos:
- **Germanisms**: phrasing that reads as translated-from-German rather than natural English (e.g., "We could show that..." instead of "We showed that...", overly long compound nominal constructions, word-order calques). Always point these out.
- Awkward or non-idiomatic phrasing.
- Sentence length: the user prefers **short, direct, punchy sentences** — one main claim per sentence where possible. Flag sentences that are doing too much at once and suggest splitting.
- Tone: prefer **less stiff**, more natural academic English over traditional/formal stiffness — but still rigorous and precise. Flag overly bureaucratic or archaic phrasing.
- Filler words / hedges ("clearly", "obviously", "it is easy to see", "in fact", "actually"): **only flag these if they look suspicious** — i.e., if they might be hiding a non-trivial step, or if removing them would change the claim. Don't flag harmless, conventional uses.

### 3. Scientific Writing
Structural and argumentative issues:
- Vague or unfalsifiable claims (e.g., "significantly better", "much faster") — suggest quantifying or citing.
- Strong/overgeneralized claims — suggest narrower wording.
- Places where evidence, citation, or quantification seems to be missing — mark with `[add citation]`, `[quantify claim]`, etc.
- Missing definitions — if a term may need prior definition, say "If this term has not been defined earlier, define it here" rather than inventing a definition.
- **Transitions and flow**: the user cares about this. If a passage starts or ends abruptly, or a section connects poorly to the next, actively **suggest** a transition sentence or describe what kind of bridge is missing — don't just flag it.

### 4. Terminology Consistency
The user wants **strict** consistency: the same mathematical object/concept should always be referred to with the same term (e.g., not alternating between "operator" and "mapping" for the same object).

**Verify this with grep — do not do it from memory.** Reading a long document leaves an impressionistic sense of which words appeared; that is not good enough for a table that claims to list every occurrence.

Method:
1. While reading, note candidate variant sets (synonym pairs, symbol spellings, hyphenation, capitalization).
2. For each set, grep the whole in-scope tree for every variant, with line numbers:
   `grep -rnE '\b(operator|mapping|map)\b' *.tex`
   For notation, grep the command: `grep -rn '\\mathcal{A}' *.tex`
3. Report the line numbers grep actually returned, and the actual counts.
4. Only report a set as inconsistent once you have seen both variants in the output. A single hit inside a quotation, a `\cite` key, or a comment is not an inconsistency — check the context before flagging.

Also worth grepping, since they are mechanical and easy to miss by eye: hyphenation (`well-posed` vs `well posed`), capitalization of named results, `\ref` vs `\cref` usage, and American/British spelling pairs.

### 5. Math / Notation (flagged for review)
- Never silently "correct" mathematical content, notation, or LaTeX that might affect meaning.
- If something looks like it could be a logical gap, missing hypothesis, notation inconsistency, or mathematical error, phrase it as a **question** for the user, not as a correction or a confident claim of error.
- For small, purely notational issues (e.g., a clear inconsistency like using both `\mathcal{A}` and `\mathcal{A}^*` for what seems to be the same operator), a question is still appropriate — don't fix it.
- It's fine to briefly explain *why* something looks questionable, but keep it concise; big mathematical questions are for the user to resolve themselves (possibly with a stronger model) — the lector's job is just to point at the spot.

**Rendering a questioned equation.** When a Math/Notation question is about a displayed equation and seeing it typeset would make the question easier to judge, render it with the `latex-preview` skill and note that in the report. Worth doing for dense displays, alignment and `\substack` constructions, and anything where the question is "does this say what you meant". Not worth doing for inline symbols. Render at most a handful of snippets per review, and never let rendering delay the report — the report is the deliverable.

## Severity scale

Use these three levels consistently across all categories (except Typos, which don't need severity):

- **High** — likely to confuse a reader, weaken the argument significantly, or (for Math) could indicate an actual error/gap.
- **Medium** — noticeable issue, worth fixing, but doesn't break the argument.
- **Low** — minor/stylistic, nice-to-fix.

### Reporting budget

A report that lists every Low finding in a 40-page chapter is unreadable, and an unreadable report gets skimmed — which defeats the skill.

- Report **all High and Medium** findings. These are never truncated.
- Cap **Low** findings at **10 per category**. Keep the ten most worth fixing.
- Cap **Typos** at **30**. Typos are cheap to list, but a wall of them buries everything below.
- When you truncate, say so directly under the table: *"12 further Low-severity items omitted; ask for the full list if you want them."* Never truncate silently.
- If one issue recurs (the same Germanism ten times, the same missing thin space), report it **once** with a representative line and the other line numbers — "also at 44, 71, 98, 210" — not as ten rows.

## Report format

Always output a single markdown block with this structure. Omit a category's table only if there is nothing to say — but still include the category heading with "No issues found."

```markdown
# Lector Report — [filename or "Paragraph"]

*Scope: [what was reviewed; for multi-file, which files were read for consistency]*

## Typos

| Line | Issue | Fix |
|------|-------|-----|
| ...  | ...   | ... |

(or: *No issues found.*)

## Language / Style

| Line | Severity | Issue | Suggestion |
|------|----------|-------|------------|
| ...  | ...      | ...   | ...        |

## Scientific Writing

| Line | Severity | Issue | Suggestion |
|------|----------|-------|------------|
| ...  | ...      | ...   | ...        |

## Terminology Consistency

| Term(s) | Lines | Severity | Issue |
|---------|-------|----------|-------|
| ...     | ...   | ...      | ...   |

## Math / Notation (questions for the author)

| Line | Severity | Question |
|------|----------|----------|
| ...  | ...      | ...      |
```

In **talk mode** the same five tables are used, with the per-category adjustments in `references/talk-mode.md`.

## Notes

- This applies equally to dissertation chapters, paper sections/drafts, abstracts, single freshly-written paragraphs, and beamer talks — same workflow and same report format regardless of scope.
- Preserve LaTeX commands, environments, citations, labels, and notation exactly — never alter the source, only comment on it.
- American English spelling/conventions.
