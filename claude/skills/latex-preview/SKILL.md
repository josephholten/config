---
name: latex-preview
description: Render LaTeX snippets into a growing transcript PDF, viewed live in zathura, so math discussed in the conversation can actually be looked at typeset. Compiles each snippet against the current manuscript's own preamble (precompiled, so it stays fast no matter how long the discussion gets) and appends it to preview.pdf, which zathura reloads in place. Use whenever an equation, derivation, table, or tikz picture under discussion would be easier to judge rendered than as source — including when asked to "show", "render", "preview", or "let me see" a piece of LaTeX.
---

# LaTeX Preview

Renders LaTeX fragments into a running transcript PDF so math under discussion can be seen typeset, using the manuscript's own macros.

## The tool

`./latexpreview` (in this skill directory; not on `PATH` — invoke it by path).

    latexpreview init [--manuscript FILE] [--generic] [--quiet]
    latexpreview add [--title TEXT] [FILE|-]
    latexpreview doc --out FILE [--title TEXT] [--open] [FILE|-]
    latexpreview status | open | reset

Two output modes. **`add`** appends to a running transcript — the thread of a
discussion, accumulating. **`doc`** compiles one standalone PDF to a path you
choose and leaves the transcript alone — a document that gets regenerated in
place. Use `add` while talking through math, `doc` to produce an artifact.

## Workflow

1. **Init once per session**, from the manuscript's directory:

       ~/.claude/skills/latex-preview/latexpreview init

   It finds the manuscript itself, extracts the preamble, and precompiles it to a `.fmt`. With no manuscript around (or when the snippet must not depend on one) use `--generic`. A manuscript preamble that does not compile standalone falls back to the generic one automatically — that is reported, not fatal.

2. **Add a snippet** — body only, no preamble, no `\begin{document}`:

       ~/.claude/skills/latex-preview/latexpreview add --title "weak form" - <<'EOF'
       \begin{align}
         a(u,v) = \int_\Omega \nabla u \cdot \nabla v \,dx
       \end{align}
       EOF

   Each `add` compiles one small PDF and appends it to `preview.pdf`. Cost is constant in transcript length — snippet 80 costs what snippet 1 cost.

   `add` reports which page the snippet landed on, and launches zathura itself if it is not already up. zathura watches the file and reloads in place, keeping the page position; because pages are only ever appended, existing pages never shift. Pass the page number on to the user with the answer — they may not be looking at that window.

3. **`open`** re-launches the viewer if it was closed; it needs at least one snippet to exist. **`status`** reports the preamble in use, the snippet count, and whether the viewer is running.

4. **Compile a standalone document** with `doc`. It inits on demand, so this
   works as a first command:

       ~/.claude/skills/latex-preview/latexpreview doc \
         --out report-math.pdf --title "Math questions" --open - <<'EOF'
       \[ \mathcal{A}_h u = f \]
       \emph{Question:} same operator as $\mathcal{A}^*$?
       EOF

   The body is document content only, exactly as for `add`. `--open` shows it
   in zathura, one viewer per output path — regenerating the file reloads the
   window already showing it instead of stacking up another.

   `doc` compiles with `-halt-on-error`, so one bad line kills the whole
   document. When generating a document from many independent pieces, drop the
   piece that fails rather than losing everything.

   The page geometry comes from the manuscript's class: a paper preamble gives
   A4, a beamer preamble gives 160×90mm slide pages. Pass `--generic` to `init`
   beforehand for a plain A4 article — at the cost of the manuscript's macros.

5. **`reset`** clears the transcript. Do this only when the user asks, or when starting a genuinely new topic — the transcript's value is that it accumulates.

## Notes

- Always pass `--title`, so a long transcript stays navigable.
- Macro edits to the manuscript are picked up automatically: if any `.tex` beside it is newer than the preamble stamp, the preamble and format rebuild on the next `add`.
- Snippets use the manuscript's macros, so `\R`, `\norm{...}`, custom operators and so on work as written. That is the point — do not expand them into plain LaTeX.
- A failed snippet compile reports the LaTeX error and leaves the transcript untouched. Fix the snippet and re-add; do not `reset`.
- This renders, it does not edit. Never modify the manuscript to make a snippet compile.
