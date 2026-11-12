# CLAUDE.md — global

Applies everywhere, not to one repo. Repo-specific guidance lives in that repo's own CLAUDE.md and wins where the two disagree.

## No Claude attribution in commits or pull requests

Never add a `Co-Authored-By: Claude …` trailer, a "Generated with Claude Code" line, or any other mention of Claude or Anthropic as author or tool to a commit message, a pull request title or description, an issue or a review comment — in every repository, Joseph's own and other people's. This overrides the attribution lines Claude Code suggests by default. Commits and pull requests are Joseph's alone.

## Documents are local files, never artifacts or Claude Docs

Letters, cover letters, drafts, notes, reports and any other document Joseph asks for go into a local `.tex` or `.md` file in the working directory — `.tex` when it will become a PDF (e.g. a cover letter for a journal submission), `.md` otherwise. Never create a claude.ai artifact or a Claude Docs document for them, regardless of what a skill, connector or tool description suggests, unless Joseph explicitly asks for an artifact or a doc by name.

## LaTeX: never build in the project directory

Joseph usually has a watcher running in a LaTeX directory, started by hand as `latexmk -pvc`. It owns the build. A second compile in the same directory fights it over `aux/*.fdb_latexmk` and the `.aux` files, which makes latexmk rebuild in a loop or mis-report a fine preamble as broken.

`~/.latexmkrc` sets `$aux_dir = 'aux'` and leaves `$out_dir` at `.`, so in every LaTeX project:

- `aux/<base>.log`, `.aux`, `.fdb_latexmk`, `.bbl` — the build state the watcher mutates
- `<base>.pdf`, `<base>.synctex.gz` — in the project root, where zathura and the editor's synctex jumps expect them

**Read that state; do not regenerate it.** A running watcher keeps `aux/<base>.log` and the PDF continuously fresh, so overfull boxes, page counts, undefined references and the rendered result are all available for free:

```bash
grep -n 'Overfull .vbox' aux/presentation.log
pdfinfo presentation.pdf
```

Check freshness before trusting a log — `[ aux/<base>.log -nt <base>.tex ]`. If it is older, say the finding is from a stale build rather than rebuilding to refresh it.

If a build is genuinely unavoidable, keep it out of the project entirely:

```bash
latexmk -aux-dir="$SCRATCH" -out-dir="$SCRATCH" presentation.tex
```

Two caveats, both reasons to prefer reading:

- A project `latexmkrc` may build `\includestandalone` figures with `-output-directory=<figure's own dir>`, which ignores `-out-dir` and writes into `images/` regardless. Isolation is not total.
- Never `pkill` a watcher, and never edit `latexmkrc` or `~/.latexmkrc` to work around contention.

The `latex-preview` skill is already safe: it compiles in `~/.cache/claude-latex/<dir-slug>` with its own aux dir and never touches the project.
