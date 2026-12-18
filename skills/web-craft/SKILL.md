---
name: web-craft
description: |
  Load before writing or changing any web UI, even a small one: page layout, components, CSS,
  theme, color, typography, spacing, motion, responsive behavior, cutting motion that no longer
  earns its place, or a design review. Load it even
  if you think you know it; the file is the source of truth. It routes to the module that owns the
  job (polish, motion, gesture, review, performance, layout stability, UI research, mobile).
  Also load when the user says 重做前端 / 改版 / 界面 / 页面 / 样式 / 主题 / 浅色 / 深色 / 配色 /
  排版 / 间距 / 太丑 / 太挤 / 看着不对 / 加动效 / 动画 / 动效太多 / 动画太多 / 交互 / 手机端 / dashboard / 后台 /
  组件 / 设计评审 / 页面跳动 / 布局偏移 / 动画打断 / 界面调研.
  Not for backend, API, data-fetching, or state-management work on its own; load it for the UI layer
  of a full-stack task. Not for critiquing a screenshot, mockup, or design system that has no code
  behind it (design-practice).
metadata:
  version: "0.3.0"
---

# Web design engineering

One entry point, twenty modules. This file does one thing: classify the job and route to the
module that owns it. The modules carry the standards, and they are
[Emil Kowalski's design-engineering skill set](https://github.com/emilkowalski/skills), carried
verbatim under `modules/` — the entry point adds routing and overrides nothing.

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to design and build web interfaces with you — design, motion, review, or platform
> fixes. What are we working on?

Otherwise, start on the request.

## How to dispatch

1. **Classify by the job, not the words.** "Make this popover feel right" is a motion build;
   "why does my drawer stutter" is performance; "review the motion in this diff" is a critique.
   Use the routing table below.
2. **Read the module in full before acting** — `modules/<module>/MODULE.md`. Read its sibling files
   only when the module tells you to; each module names its own references.
3. **The module is the standard.** Its gates, hard rules, output formats, and refusals apply
   unchanged. If a module says "don't animate this", that is the answer — this file does not soften
   it, and having an entry point is never a reason to skip a gate.
4. **A routed module's Initial Response does not fire.** Those greetings are for a bare invocation
   of the module on its own. When this entry point routed a concrete task to it, start the work.
5. **Explicit-only modules stay explicit.** `review-animations`, `prototype`, and `pick-ui-library`
   are entered only when it is explicit: the user asks for that job (a critique, variants, a
   library pick), the user names the module, or the module you already routed to tells you to
   invoke it — `animate` does exactly that when the task turns out to need a component. This entry
   point never adds one on its own initiative.
6. **The user naming a module wins.** If they ask for `prototype` or `review-animations` by name,
   route straight there; the table below is for jobs they describe instead.
7. **Load one module at a time.** A chain of five modules is a few thousand lines of context. Read
   the module that owns the job; the next one only when its turn comes.
8. **A module's own variants and handoffs beat this file's sequences.** Where a module defines
   `execute <plan>`, `keep <variant>`, or a handoff of its own, that path wins over "Combining
   modules" below.
9. **State the route in one line** before the work starts — "Motion build → `animate`".
10. **Nothing matches?** Say so and work from your own judgment. Do not force a module.

## Routing table

### Build

| The user wants | Module | Comes back |
| --- | --- | --- |
| Research how the best products solve a UI problem — references, prior art, "how do the best apps do this?", or a handoff prompt | [`ui-research`](modules/ui-research/MODULE.md) | One recommendation with exact values, or a handoff prompt |
| Build or change a piece of UI — a page, a component, a polish pass | [`emil-design-eng`](modules/emil-design-eng/MODULE.md) | Design decisions plus implementation at the house bar |
| Add or change motion on a named component — animate it, build a transition | [`animate`](modules/animate/MODULE.md) | Implementation: tool, properties, curve, duration, reduced motion |
| Several elements move together — a staggered list, a hero entrance, a view swap | [`choreograph`](modules/choreograph/MODULE.md) | What moves, in what order, how much overlap, what stays still |
| Drag, swipe, or sheet interactions that follow the finger | [`gestures`](modules/gestures/MODULE.md) | Track and release phases, interruptibility, the gesture implementation |
| The same, in a React Native or Expo app | [`animate-expo`](modules/animate-expo/MODULE.md) | Reanimated and Gesture Handler implementation |
| Several genuinely different versions to flip through and pick one | [`prototype`](modules/prototype/MODULE.md) *(explicit only)* | Variants behind a visual picker |
| Pick a UI library — "which one should I use", "should I install X" | [`pick-ui-library`](modules/pick-ui-library/MODULE.md) *(explicit only)* | One curated pick, or a clear "not covered" |
| Sonner toasts — setup, styling, or toasts that misbehave | [`ask-sonner`](modules/ask-sonner/MODULE.md) | Working setup, recipes, troubleshooting |

### Review and harden

| The user wants | Module | Comes back |
| --- | --- | --- |
| Review UI or design code that is not motion | [`emil-design-eng`](modules/emil-design-eng/MODULE.md) | Findings in its required Before/After/Why table |
| A motion review of a diff or a file, against a strict craft bar | [`review-animations`](modules/review-animations/MODULE.md) *(explicit only)* | Tiered findings against ten standards |
| Audit all motion in a codebase and plan the fixes | [`improve-animations`](modules/improve-animations/MODULE.md) | Prioritized audit plus self-contained plans any agent can execute |
| Sweep a page or a codebase for what should animate — and what should not | [`find-animation-opportunities`](modules/find-animation-opportunities/MODULE.md) | A short, high-conviction list with exact recipes, read-only |
| Too much motion — find the animations that earn nothing and remove them | [`remove-animations`](modules/remove-animations/MODULE.md) | What to delete or reduce, with removal hazards checked |
| Stress-test a component with worst-case data | [`break-ui`](modules/break-ui/MODULE.md) | What broke, behind a demo/worst-case toggle, with fixes |

### Diagnose

| The user wants | Module | Comes back |
| --- | --- | --- |
| Motion drops frames, stutters, feels janky | [`animation-performance`](modules/animation-performance/MODULE.md) | The named cause plus the fix, and what still needs a real device |
| The same, in a React Native or Expo app — `animation-performance` is web-only | [`animate-expo`](modules/animate-expo/MODULE.md) | Reanimated and Gesture Handler implementation |
| An animation jumps, restarts, ignores clicks, or can't be closed while it's opening | [`interrupt-ui`](modules/interrupt-ui/MODULE.md) | What breaks when interrupted, the cause, the fix |
| Content jumps while loading or after a click — layout shift, CLS, late fonts, images, or data | [`fix-layout-shift`](modules/fix-layout-shift/MODULE.md) | Causes ranked by severity, fixes with before/after videos |
| A web app feels wrong on a phone | [`mobile-native`](modules/mobile-native/MODULE.md) | Symptom → fix, across the platform layer |

### Foundations

| The user wants | Module | Comes back |
| --- | --- | --- |
| The principles behind fluid, gesture-driven interaction — why a drag, sheet, or spring feels right | [`apple-design`](modules/apple-design/MODULE.md) | Interaction design at the platform level |
| A name for a motion effect — "what's it called when…" | [`animation-vocabulary`](modules/animation-vocabulary/MODULE.md) | The term, quoted from the glossary |

## Type and scale

The measurable floors — contrast, minimum sizes per surface, touch targets, body measure, and CJK
typesetting — hold on every route and live in
[`references/type-and-scale.md`](references/type-and-scale.md). They are ours, not a module: read
them when the job sets type, color, or a fixed-size surface, and let the module's own rule win
where the two disagree.

## Combining modules

One module owns the job; the others inform it. The sequences that come up most:

- **A new page or feature** — `ui-research` when the user wants references or a researched direction
  before building, then `emil-design-eng` for the design decisions, then `animate` when the
  page has a motion moment worth building, `choreograph` once several elements move together, and
  `gestures` when the feature has a drag or a sheet. `pick-ui-library` only when the user asks for a
  library pick or `animate` hands off to it; `break-ui` as an offer before shipping, not a step;
  `review-animations` only on request.
- **"This animation feels off"** — `animate` by default, because that is a build question;
  `choreograph` when several elements move together, `gestures` when the finger is involved,
  `animation-performance` when it drops frames; `review-animations` only when the user asks for a
  critique. Different questions; do not substitute one for another.
- **Content moves or an animation breaks mid-interaction** — `fix-layout-shift` when content moves
  without the user asking (late fonts, images, data, banners); `interrupt-ui` when an animation
  jumps, restarts, or blocks clicks when triggered quickly; `animation-performance` when frames
  drop.
- **A codebase-wide motion pass** — `improve-animations` when motion should stay and needs fixing,
  `remove-animations` when the diagnosis is too much motion. Once `improve-animations` has written
  the plans, use its own `execute <plan>` variant, which dispatches the executor and reviews the
  diff against the `review-animations` bar.
- **A phone pass** — `mobile-native` removes the platform tells, then `animate` handles any motion
  it has.
- **An undecided design direction** — `prototype` to diverge, then its own `keep <variant>` to
  promote the winner and delete the harness.

These are defaults, not a pipeline: a module's own invocation variants and handoffs win, and each
module is loaded only when its turn comes.

When two modules claim the same job, the specialist wins: `animation-performance` over
`emil-design-eng` on jank, `fix-layout-shift` over `emil-design-eng` on content that jumps,
`interrupt-ui` over `animate` when an animation breaks on interruption, `review-animations` over
`animate` on a critique, `choreograph` over `animate` when several elements share an event,
`gestures` over `animate` when a finger drives it, and `remove-animations` over
`improve-animations` when the fix is subtraction.

## With design-practice

A build request stays here. Two parts of designing a page are not craft decisions and have a home
in `design-practice`:

- **The words, before the layout settles.** When the page's copy is not supplied, `ux-copy` writes
  it. Copy decides how much room a section needs; laying out placeholder text and filling it in
  later reverses the order.
- **The review, once the page renders.** Screenshot the built page and run `design-critique` on it:
  first impression, usability, hierarchy, consistency. It judges the result, not the code; findings
  that need code come back to `emil-design-eng`.

`design-handoff` applies only when a separate engineer implements the design. A design that cannot
be rendered yet — a Figma file, a mockup — belongs to `design-practice`, not here.

## Not this skill

- A Figma file, mockup, copy deck, or research transcript — that is `design-practice`.
- System or architecture decisions — that is `architecture-ablation`.
- Technical figures and diagrams — that is `tech-diagrams`.
- Handing work to an external agent — that is `external-agent-handoff`.

## Attribution

Everything under `modules/` is [Emil Kowalski](https://github.com/emilkowalski/skills)'s work,
carried verbatim under the MIT license kept at
[`modules/LICENSE.txt`](modules/LICENSE.txt). Route to the modules; never edit one to fit a task —
if a module is wrong for the job, the route was wrong.

Four mechanical changes keep the single entry point single and the skill loadable where Amp serves
it:

- each module's `SKILL.md` is renamed `MODULE.md` — agents discover any file named `SKILL.md` as a
  skill of its own, which would turn one entry point into twenty-one;
- the module-internal references to that filename were updated to match;
- the upstream `LICENSE` gains a `.txt` extension, so every file in the skill has one;
- the two literal U+FFFD characters in `break-ui` are written as the escape `\uFFFD`. Upstream uses
  the replacement character to illustrate a broken surrogate pair, and hosted serving refuses a
  skill whose files contain one — this alone kept the whole skill out of the index.

Module text is otherwise byte-identical to upstream.
