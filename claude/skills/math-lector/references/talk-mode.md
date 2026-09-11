# Talk mode

Loaded when the review target is a beamer document. Slides are not prose, and reviewing them as prose produces bad advice — a frame that would be a terrible paragraph is often a good slide.

The report format is unchanged: the same five categories, the same severity scale, the same reporting budget. What changes is what counts as a finding.

## First: separate the two registers

A beamer source holds two different kinds of text, and they are judged by opposite standards.

- **Slide body** — what the audience *reads*. Telegraphic is correct. Fragments, no finite verb, no article: fine. Never flag a slide bullet for being a sentence fragment.
- **`\note{...}`** — what the speaker *says*. This is prose, and all the normal Language/Style rules apply: Germanisms, punchy sentences, natural tone. It also has to be speakable aloud — see below.

Say in the report header which registers were in scope. If a deck has notes and the user asked about "the talk", review both, and mark each finding with which one it is in (`frame 12 / note` vs `frame 12 / slide`).

## Locating findings

Line numbers still come from the file, but a line number alone is hard to act on in a 900-line deck. Give **both**: the frame and the line.

Number frames in document order — frame 1 is the first `\begin{frame}`, matching the compiled PDF closely enough to navigate. Get the map once:

    grep -n 'begin{frame}' presentation.tex | nl

Then write the Line cell as `14 / 512` (frame 14, line 512), and say in the header that this is the convention.

## Category adjustments

### 1. Typos
Unchanged. A typo on a projected slide is more visible than one in a paper — everyone in the room stares at it for two minutes. No severity, but do not truncate aggressively here.

### 2. Language / Style
- **Slide body**: only flag things that hurt at reading speed — inconsistent bullet grammar within one list (three noun phrases and one full sentence), a bullet long enough to wrap to three lines, needless words in a title. Do *not* flag fragments, missing articles, or telegraphic style.
- **Notes**: full normal rules, plus **speakability**. Flag anything that is hard to say out loud: nested subordinate clauses, a sentence whose main verb arrives after 30 words, symbol-dense phrasing that has no spoken form ("for all $x \in \Omega_h^k$" read aloud is a mouthful — suggest what the speaker should actually say).

### 3. Scientific Writing
This is where talk mode diverges most.

- **One idea per frame.** If a frame carries two unrelated claims, flag it and say where to split. This is the single most valuable finding in a talk review.
- **Frame titles as the argument.** Read the title list alone (`grep -n 'begin{frame}'`). The titles should tell the story of the talk by themselves. If they read as a list of topics rather than a line of argument, say so and suggest retitling. Titles that are just nouns ("Numerics", "Results") are a missed opportunity — a title that states the claim ("Shear locking vanishes as $k$ grows") does work for you.
- **Density.** Flag frames that cannot be absorbed in the time they will get: more than ~6 bullets, more than ~2 displayed equations, a table with more than ~5 rows of numbers. Suggest what to cut or move to a backup slide.
- **Notation recall.** The audience saw a symbol once, 20 minutes ago, and will not remember it. If a frame uses notation introduced much earlier without restating it, flag it with both frame numbers — "$\mathcal{A}_h$ was defined on frame 6, used again here on 19 with nothing on screen to recall it."
- **Payoff.** Every results frame should make clear what the audience is supposed to conclude. If a plot or table is shown with no claim attached, flag it: "what should the audience take away from this figure?"
- **Arc.** Check that the talk has a motivation, a clear statement of the contribution, and an outlook. Flag a missing one. Check the final frame actually closes rather than trailing off.
- **Time budget.** If the user gave a duration, estimate it: roughly 1–2 minutes per content frame, more for a frame with a derivation. Say whether the deck fits, and if it does not, say which frames are the candidates to cut. If no duration was given, do not guess one — note the frame count and leave it.

Findings that do *not* apply on slides: "add citation" for every claim (a `\cite` key in `\footnotesize` is enough), and demands to quantify in the slide body when the number is in the notes.

### 4. Terminology Consistency
Stricter than in a paper, not looser. A reader can page back; an audience cannot. If frame 8 says "operator" and frame 19 says "mapping" for the same object, that is a **High**, not a Medium.

Grep as usual, and additionally check that a symbol is spelled the same on the slide as in the note that describes it.

### 5. Math / Notation
- Same questions-only rule.
- Additionally flag notation that is fine on paper but illegible projected: deeply nested subscripts, `\substack`, anything inside `\footnotesize` in a displayed equation, or a symbol distinguished from another only by a hat or a prime at small size.
- An equation on a slide that is never referred to in the note is worth a question: is it load-bearing, or is it there for reassurance?

## Overlays, figures, and mechanics

Worth a line in Scientific Writing when they affect comprehension, not as separate categories:

- `\pause` / `\onslide` used so heavily that the frame is unreadable in the printed handout.
- A figure with no axis labels, or with font too small relative to the slide — check `width=` against the source figure's own font size.
- A frame marked `[t]` whose content is short enough to look stranded.
- A frame that silently overflows the bottom of the slide — see below.

Report all of these as concrete frame numbers, never as a general warning.

### Overflowing frames

This one is not a judgement call, so do not eyeball it. **Read the existing build log; never compile the deck yourself** — a `latexmk -pvc` watcher usually owns the build, and a second compile fights it (see the global `CLAUDE.md` rule).

    grep -n 'Overfull .vbox' aux/presentation.log

`$aux_dir = 'aux'` is the convention, so the log is `aux/<base>.log`, not beside the source. If it is missing, skip the check. If it is older than the source, either skip it or mark the finding as coming from a stale build — do not rebuild to refresh it.

    [ aux/presentation.log -nt presentation.tex ] || echo "log is stale"

Each hit names a **source line**, which the frame map above converts directly:

    Overfull \vbox (5.94354pt too high) detected at line 663

The frame is the last `\begin{frame}` at or before that line. Report it as the frame, its title and the overflow — "frame 14 (A priori error estimate) overflows by 5.9pt, so the last line is cut off" — not as a raw line number. A few points is invisible; tens of points means content is actually off the slide, which is a **High**.
