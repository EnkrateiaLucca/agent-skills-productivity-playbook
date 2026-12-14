---
marp: true
title: Ten patterns, one week
theme: automata
paginate: true
---

<style>
/* Deck-local helpers on top of the automata theme */
svg.dia { display: block; width: 100%; height: auto; margin: 40px 0 24px; overflow: visible; }
.dia .box { fill: var(--cream-card); stroke: var(--border); stroke-width: 1.5; }
.dia .box.hl { stroke: var(--accent); stroke-width: 3; }
.dia .box.dash { fill: none; stroke: var(--accent-soft); stroke-width: 1.5; stroke-dasharray: 7 5; }
.dia .t { font-family: var(--font-body); font-size: 21px; fill: var(--ink); text-anchor: middle; }
.dia .t.big { font-size: 26px; font-weight: 600; }
.dia .s { font-family: var(--font-body); font-size: 17px; fill: var(--ink-soft); text-anchor: middle; }
.dia .note { font-family: var(--font-body); font-size: 17px; fill: var(--ink-soft); }
.dia .note.ink { fill: var(--ink); }
.dia .bad { font-family: var(--font-body); font-size: 22px; font-weight: 600; fill: var(--accent); }
.dia .good { font-family: var(--font-body); font-size: 22px; font-weight: 600; fill: #2F6B45; }
.dia .bad.sm, .dia .good.sm { font-size: 17px; }
.dia .eye { font-size: 20px; text-anchor: middle; font-family: 'Noto Color Emoji', 'Apple Color Emoji', sans-serif; }
.dia .ln { fill: none; stroke: var(--accent-soft); stroke-width: 2.5; }
.dia marker path { fill: var(--cream); stroke: var(--accent-soft); stroke-width: 1.5; }
.timeline.five .pt { width: 20%; white-space: nowrap; }
.bento .cell.dim { opacity: 0.3; }
.shots { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; align-items: start; margin-top: 4px; }
.shots img { width: 100%; border: 1px solid var(--border); border-radius: 8px; display: block; }
.shots p { font-size: 15px; margin: 10px 0 0; }
.shots code { color: var(--accent); background: none; font-weight: 600; padding: 0; }
.shots h3 { font-size: 22px; margin: 0 0 10px; }
.shots p.cap { font-size: 20px; margin: 12px 0 0; text-align: left; }
/* Illustration slides: title on top, large image, caption below */
section.illus { display: flex; flex-direction: column; }
section.illus h2 { margin-bottom: 16px; }
.fig { flex: 1 1 auto; min-height: 0; display: flex; justify-content: center; }
.fig p { margin: 0; height: 100%; display: flex; justify-content: center; }
.fig img { height: 100%; width: auto; max-width: 100%; object-fit: contain; display: block; }
p.cap { text-align: center; font-size: 25px; margin: 10px 0 0; }
.fig.fixed { height: 290px; margin: -14px 0 8px; }
.fig.fixed + ul { margin: 0; }
.fig.fixed + ul li { margin-bottom: 2px; }
.shots + p { margin-top: 18px; }
p.cmd { text-align: center; margin: 8px 0 0; }
/* Recap slides: one statement line, then the list as a row of cards */
p.statement { font-family: var(--font-display); font-size: 40px; line-height: 1.25; color: var(--accent); margin: 0 0 14px; }
.cards { margin-top: 44px; }
.cards ul { list-style: none; padding: 0; margin: 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.cards li { background: var(--cream-card); border: 1px solid var(--border); border-radius: 14px; padding: 24px; margin: 0; line-height: 1.45; text-wrap: balance; }
</style>

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Working with Agent Skills · O'Reilly · Lucas Soares</div>

# Ten patterns, <em>one week</em>

The week you already have, run differently.

---

<div class="kicker">The premise</div>

## Monday morning, something lands on your desk

You own it. It ships Friday.

<div class="two-col">
<div>

### Whatever your job is

* A feature to launch
* A report to deliver
* A campaign to run
* A migration to finish

</div>
<div>

### The week has the same shape

Talk, decide, build, check, ship, hand off.

Each of those steps has a pattern attached to it now. That is what we are cataloguing today.

</div>
</div>

---

<!-- _class: dark quote -->

> <span class="mark">"</span>Work primitives are the smallest repeatable workflow units where the friction of manual execution has finally dissolved.<span class="mark">"</span>

<div class="by">Chapter 4, the definition we're working from</div>

---

<div class="kicker">The map</div>

## Ten patterns, five days

<div class="timeline five">
<div class="pt"><div class="dot"></div><div class="when">Monday</div><div class="what">Brain dumping · the one document</div></div>
<div class="pt"><div class="dot"></div><div class="when">Tuesday</div><div class="what">Composability</div></div>
<div class="pt"><div class="dot"></div><div class="when">Wednesday</div><div class="what">Reactions · priors · note-OS</div></div>
<div class="pt"><div class="dot"></div><div class="when">Thursday</div><div class="what">Hoarding · fixing the spec</div></div>
<div class="pt"><div class="dot"></div><div class="when">Friday</div><div class="what">The HTML lens · the handoff</div></div>
</div>

---

<div class="kicker">Before we start</div>

## The pieces on the table

<div class="bento">
<div class="cell wide"><h3>SKILL.md</h3><p>A folder with instructions. The agent loads it when it decides the folder is relevant. An open standard: the same folder works in Claude Code, Codex, Cursor (now Grok Build), Gemini CLI and 40+ other tools.</p></div>
<div class="cell"><h3>Prompt</h3><p>One shot. Dies with the session.</p></div>
<div class="cell"><h3>Memory file</h3><p>Facts that are true every session.</p></div>
<div class="cell"><h3>Connector / MCP</h3><p>Reaches into a live system.</p></div>
<div class="cell wide"><h3>Subagent</h3><p>A worker with its own context window. Runs in parallel and reports back.</p></div>
</div>

---

<style scoped>table { width: auto; }</style>

## Which one, when

| | Use it when | If you pick wrong |
|---|---|---|
| Prompt | You will do it once | You retype it forever |
| SKILL.md | It has steps and makes a file | A folder nobody opens |
| Memory file | It is true every session | Context bloat |
| Connector | The data lives elsewhere | Setup you never use |
| Subagent | It is slow and independent | Coordination overhead |

<div class="kicker" style="margin-top:20px">That is the whole taxonomy. We are done with it.</div>

---

<div class="kicker">Before we start · Why skills scale</div>

## Progressive disclosure

| Level | What loads | When | Cost |
|---|---|---|---|
| 1 | `name` + `description` | Always, at startup | ~100 tokens per skill |
| 2 | The SKILL.md body | When the skill triggers | Under ~5k tokens |
| 3 | `references/`, `scripts/`, `assets/` | When the agent reads or runs them | Zero until used |

<div class="kicker" style="margin-top:20px">Install fifty skills and pay for one. SKILL.md is the map, the folder is the territory.</div>

---

<!-- _class: dark -->

<div class="kicker">A skill, in full</div>

```markdown
---
name: meeting-to-tasks
description: Turn a meeting recording into filed notes and tasks.
---

1. Transcribe the recording
2. Extract decisions, owners, deadlines
3. Write the note to the project folder
4. Push open items to the task manager
```

Markdown and a folder. Now let's run your week.

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Monday, 8:40am</div>

# You know what to do.

You just haven't <em>written it down</em>.

---

<div class="kicker">Pattern 1 · Brain dumping</div>

## Talk first, structure never

<svg class="dia" style="margin: 89px 0 71px" viewBox="0 0 1152 104"><defs><marker id="ah12" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><rect class="box hl" x="13" y="2" width="212" height="98" rx="8"/><text class="t" x="119" y="46">You, talking</text><text class="s" x="119" y="74">60 seconds</text><rect class="box" x="303" y="2" width="212" height="98" rx="8"/><text class="t" x="409" y="46">Transcribe</text><text class="s" x="409" y="74">a script, not a model</text><rect class="box" x="592" y="2" width="212" height="98" rx="8"/><text class="t" x="698" y="46">Extract</text><text class="s" x="698" y="74">the model's job</text><rect class="box hl" x="881" y="2" width="255" height="98" rx="8"/><text class="t" x="1008" y="46">A file on disk</text><text class="s" x="1008" y="74">tasks, notes, a draft</text><path class="ln" d="M236,51 H293" marker-end="url(#ah12)"/><path class="ln" d="M527,51 H581"/><path class="ln" d="M816,51 H870"/></svg>

You no longer have to be organised to produce organised output.

---

<div class="kicker">Pattern 1 · In the wild</div>

## Three sizes of the same move

<div class="stat-grid">
<div class="stat"><div class="num">1</div><div class="label">Granola takes the live transcript and returns a follow-up email, the action list and a post to Slack</div></div>
<div class="stat"><div class="num">50</div><div class="label">Interview transcripts in, a CSV and a dashboard out</div></div>
<div class="stat"><div class="num">4h → 15m</div><div class="label">Interview recordings compressed straight into roadmap decision files</div></div>
</div>

---

<!-- _class: dark -->

<div class="kicker">Demo · Monday</div>

```bash
$ claude "process my latest voice memo"

   ⎿ transcribe ~/memos/2026-09-01.m4a --process
   ⎿ wrote  ~/notes/week-plan.md
   ⎿ created 6 tasks, 2 with deadlines
```

The transcription is a script. Everything after it is the model.

---

<div class="kicker">Recap · Monday morning</div>

## Brain dumping

<p class="statement">Unstructured speech in. A file on disk out.</p>

The unit of work is now having the thought. The formatting is somebody else's problem.

<div class="cards">

### You need it if

* You put off starting because starting means structuring
* Your best thinking happens away from the keyboard
* You have voice memos you never transcribed

</div>

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Monday, 2pm</div>

# One document <em>earns the thinking</em>

---

<div class="kicker">Pattern 2 · The single high-leverage artifact</div>

## Concentrate, then propagate

<svg class="dia" viewBox="0 0 1152 262"><rect class="box hl" x="28" y="66" width="267" height="128" rx="8"/><text class="t" x="161" y="124">The one document</text><text class="s" x="161" y="154">the only thing you hand-edit</text><path class="ln" d="M300,130 C420,130 420,31 535,31"/><path class="ln" d="M300,130 C420,130 420,96 535,96"/><path class="ln" d="M300,130 C420,130 420,163 535,163"/><path class="ln" d="M300,130 C420,130 420,228 535,228"/><rect class="box" x="545" y="1" width="280" height="61" rx="8"/><text class="t" x="685" y="38">Tickets</text><rect class="box" x="545" y="66" width="280" height="61" rx="8"/><text class="t" x="685" y="103">The update email</text><rect class="box" x="545" y="133" width="280" height="61" rx="8"/><text class="t" x="685" y="170">The brief</text><rect class="box" x="545" y="198" width="280" height="61" rx="8"/><text class="t" x="685" y="235">The schedule</text><text class="note" x="856" y="110">disposable</text><text class="note" x="856" y="144">regenerate on demand</text></svg>

---

<div class="kicker">Pattern 2 · Why it holds</div>

## Shrink the surface you touch

Public roadmap drafts generated from the internal document get accepted at **70 to 80%**. One document carries enough signal to survive propagation.

You want to touch less of the work because everything you do touch should matter more.

<div class="kicker">Anti-pattern in the room: hand-correcting the ticket instead of the roadmap. Do it twice and the two documents stop agreeing.</div>

---

<div class="kicker">Where we are</div>

## The week board

<div class="bento">
<div class="cell"><h3>Mon AM</h3><p>Brain dumping</p></div>
<div class="cell"><h3>Mon PM</h3><p>One document</p></div>
<div class="cell dim"><h3>Tue</h3><p>Composability</p></div>
<div class="cell dim"><h3>Wed AM</h3><p>Reactions</p></div>
<div class="cell dim"><h3>Wed PM</h3><p>Priors · note-OS</p></div>
<div class="cell dim"><h3>Thu</h3><p>Hoarding</p></div>
<div class="cell wide dim"><h3>Fri</h3><p>The lens and the handoff</p></div>
</div>

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Tuesday</div>

# The kickoff call and its <em>four descendants</em>

---

<div class="kicker">Pattern 3 · Composability</div>

## Outputs become inputs

<svg class="dia" style="margin: 55px 0 39px" viewBox="0 0 1152 210"><rect class="box" x="15" y="0" width="209" height="58" rx="8"/><text class="t" x="119" y="36">Recording</text><rect class="box" x="15" y="76" width="209" height="58" rx="8"/><text class="t" x="119" y="112">Monday's memo</text><rect class="box" x="15" y="151" width="209" height="58" rx="8"/><text class="t" x="119" y="187">An email thread</text><path class="ln" d="M232,29 C330,29 330,104 413,104"/><path class="ln" d="M232,105 H413"/><path class="ln" d="M232,180 C330,180 330,104 413,104"/><rect class="box hl" x="421" y="66" width="239" height="76" rx="8"/><text class="t" x="540" y="111">One briefing</text><path class="ln" d="M668,104 C760,104 760,29 847,29"/><path class="ln" d="M668,105 H847"/><path class="ln" d="M668,104 C760,104 760,180 847,180"/><rect class="box" x="855" y="0" width="280" height="58" rx="8"/><text class="t" x="995" y="36">Spec</text><rect class="box" x="855" y="76" width="280" height="58" rx="8"/><text class="t" x="995" y="112">Task list with owners</text><rect class="box" x="855" y="151" width="280" height="58" rx="8"/><text class="t" x="995" y="187">Decision log</text></svg>

The skill you develop is context math: <em>is this enough to generate X?</em>

---

<!-- _class: illus -->

<div class="kicker">Pattern 3 · Composability</div>

## Separate skills, reviewed handoffs

<div class="fig">

![separate-skills.jpg](assets/separate-skills.jpg)

</div>

<p class="cap">Run a skill. Read its output. Pass it on.</p>

---

<div class="kicker">Pattern 3 · The caution</div>

## Keep the stations separate

<svg class="dia" viewBox="0 0 1152 380"><defs><marker id="ah24" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><text class="bad" x="13" y="22">✗ One mega-skill, end to end</text><rect class="box dash" x="8" y="44" width="995" height="112" rx="10"/><rect class="box" x="33" y="67" width="196" height="66" rx="6"/><text class="t" x="131" y="107">Brain dump</text><rect class="box" x="297" y="67" width="196" height="66" rx="6"/><text class="t" x="395" y="107">Extract</text><rect class="box" x="561" y="67" width="196" height="66" rx="6"/><text class="t" x="659" y="107">Draft</text><rect class="box" x="797" y="67" width="196" height="66" rx="6"/><text class="t" x="895" y="107">Final artifact</text><path class="ln" d="M238,100 H288"/><path class="ln" d="M502,100 H552"/><path class="ln" d="M766,100 H788"/><text class="bad sm" x="1016" y="106">no exit</text><text class="good" x="13" y="244">✓ Isolated skills, a human between each</text><rect class="box hl" x="33" y="268" width="196" height="66" rx="6"/><text class="t" x="131" y="308">Brain dump</text><rect class="box hl" x="297" y="268" width="196" height="66" rx="6"/><text class="t" x="395" y="308">Extract</text><rect class="box hl" x="561" y="268" width="196" height="66" rx="6"/><text class="t" x="659" y="308">Draft</text><rect class="box hl" x="797" y="268" width="196" height="66" rx="6"/><text class="t" x="895" y="308">Final artifact</text><path class="ln" d="M238,301 H288" marker-end="url(#ah24)"/><path class="ln" d="M502,301 H552" marker-end="url(#ah24)"/><path class="ln" d="M766,301 H788" marker-end="url(#ah24)"/><text class="note ink" x="1016" y="296">you read</text><text class="note ink" x="1016" y="321">between each</text><text class="eye" x="263" y="372">&#x1F441;</text><text class="eye" x="527" y="372">&#x1F441;</text><text class="eye" x="777" y="372">&#x1F441;</text></svg>

The compounding is real. The mega-skill is the anti-pattern.

---

<!-- _class: dark -->

<div class="kicker">Demo · Tuesday</div>

```bash
$ claude "notes from my latest meeting, then tasks from the notes"

   ⎿ meeting-obsidian → notes/2026-09-02-kickoff.md
   ⎿ notion-tasks     → 11 tasks, 4 owners
   ⎿ decision-log     → decisions/kickoff.md
```

Each skill writes a file. The next skill reads it. That is the whole interface.

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Wednesday, 9am</div>

# You show someone the draft

and <em>record what they say</em>

---

<!-- _class: illus -->

<div class="kicker">Pattern 4 · Reactive brain-dumping</div>

## Reactions sharpen the spec

<div class="fig">

![reactions.jpg](assets/reactions.jpg)

</div>

<p class="cap">Show the prototype → record the reaction → update the spec</p>

---

<div class="kicker">Pattern 4 · Reactive brain-dumping</div>

## Reactions are requirements

<svg class="dia" style="margin: 44px 0 16px" viewBox="0 0 1152 400"><defs><marker id="ah27" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><path class="ln" d="M160,166 C160,90 260,49 411,49" marker-end="url(#ah27)"/><path class="ln" d="M754,49 C900,49 992,90 992,158" marker-end="url(#ah27)"/><path class="ln" d="M992,256 C992,320 900,355 754,355" marker-end="url(#ah27)"/><path class="ln" d="M411,355 C260,355 160,330 160,262" marker-end="url(#ah27)"/><rect class="box hl" x="421" y="7" width="323" height="85" rx="8"/><text class="t" x="582" y="45">The spec</text><text class="s" x="582" y="74">sharpened, not rewritten</text><rect class="box" x="20" y="168" width="280" height="84" rx="8"/><text class="t" x="160" y="206">Transcript</text><text class="s" x="160" y="235">their words, not a summary</text><rect class="box" x="852" y="168" width="280" height="84" rx="8"/><text class="t" x="992" y="206">The prototype</text><text class="s" x="992" y="235">generated from it</text><rect class="box hl" x="421" y="313" width="323" height="85" rx="8"/><text class="t" x="582" y="351">Someone reacts, out loud</text><text class="s" x="582" y="380">60 seconds, looking at the thing</text></svg>

The signal is in the hesitation, not in the summary they send you later.

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Wednesday, 3pm</div>

# "Has someone here <em>solved this before?</em>"

---

<div class="kicker">Pattern 5 · Surfacing the priors</div>

## The arrow runs backwards

<svg class="dia" viewBox="0 0 1152 226"><defs><marker id="ah29" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><rect class="box hl" x="28" y="70" width="267" height="84" rx="8"/><text class="t" x="161" y="108">The new request</text><text class="s" x="161" y="137">the input</text><path class="ln" d="M303,112 H403" marker-end="url(#ah29)"/><rect class="box" x="413" y="70" width="210" height="84" rx="8"/><text class="t" x="518" y="119">A skill</text><path class="ln" d="M631,112 C730,112 730,28 827,28" marker-end="url(#ah29)"/><path class="ln" d="M631,112 H827" marker-end="url(#ah29)"/><path class="ln" d="M631,112 C730,112 730,197 827,197" marker-end="url(#ah29)"/><rect class="box" x="837" y="0" width="295" height="56" rx="8"/><text class="t" x="984" y="35">Research from March</text><rect class="box" x="837" y="84" width="295" height="57" rx="8"/><text class="t" x="984" y="119">An old sales call</text><rect class="box" x="837" y="169" width="295" height="56" rx="8"/><text class="t" x="984" y="204">A note from 8 months ago</text></svg>

Brain dumping goes from raw input to artifact. This one goes from the new thing back to the old things.

---

<div class="kicker">Pattern 6 · Structured note-OS</div>

## A filing system that runs itself

`claude-obsidian` layers an agent-maintained wiki on a plain Obsidian vault without touching the notes already there.

1) Drop a transcript, article, PDF or URL into an `inbox/` folder
2) Say **ingest**
3) The agent files each entity and concept as its own page and cross-links it into everything captured before
4) After each ingest, it rewrites a 500-word hot-cache note of recent context

Karpathy's writing on the one-note approach is where a lot of people started with this.

---

<div class="kicker">Where we are</div>

## The week board

<div class="bento">
<div class="cell"><h3>Mon AM</h3><p>Brain dumping</p></div>
<div class="cell"><h3>Mon PM</h3><p>One document</p></div>
<div class="cell"><h3>Tue</h3><p>Composability</p></div>
<div class="cell"><h3>Wed AM</h3><p>Reactions</p></div>
<div class="cell"><h3>Wed PM</h3><p>Priors · note-OS</p></div>
<div class="cell dim"><h3>Thu</h3><p>Hoarding</p></div>
<div class="cell wide dim"><h3>Fri</h3><p>The lens and the handoff</p></div>
</div>

---

<!-- _class: dark quote -->

> <span class="mark">"</span>The key idea here is that coding agents mean we only ever need to figure out a useful trick once.<span class="mark">"</span>

<div class="by">Simon Willison</div>

---

<div class="kicker">Pattern 7 · Hoarding what you know how to do</div>

## Workflows worth keeping

* **Matt Pocock’s skills repo** — a working directory, made public.
* **Simon Willison’s tools repo** — over a hundred single-page HTML tools, linked to the commits and conversations that made them.

---

<div class="kicker">Pattern 7 · When to save a workflow</div>

## Three signals to freeze a workflow

1) You have pasted it more than twice
2) It has more than one step
3) It should produce a file rather than a reply

---

<!-- _class: illus -->

<div class="kicker">Pattern 8 · Refinement</div>

## When the output is wrong, fix the skill

<div class="fig">

![fix-the-skill.jpg](assets/fix-the-skill.jpg)

</div>

<p class="cap">Put the correction in the spec. Regenerate the output.</p>

---

<div class="kicker">Pattern 8 · Specs as the persistent locus of refinement</div>

## When the output is wrong, fix the skill

<svg class="dia" viewBox="0 0 1152 404"><defs><marker id="ah40" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><text class="bad" x="13" y="22">✗ Fix the output</text><rect class="box" x="28" y="42" width="211" height="72" rx="6"/><text class="t" x="133" y="85">Spec</text><rect class="box" x="312" y="42" width="211" height="72" rx="6"/><text class="t" x="417" y="85">Output</text><rect class="box hl" x="595" y="42" width="253" height="72" rx="6"/><text class="t" x="721" y="85">You hand-edit it</text><path class="ln" d="M248,78 H303"/><path class="ln" d="M532,78 H586"/><text class="bad sm" x="868" y="70">spec goes stale</text><text class="bad sm" x="868" y="98">same mistake tomorrow</text><text class="good" x="13" y="232">✓ Fix the spec</text><rect class="box hl" x="28" y="252" width="211" height="72" rx="6"/><text class="t" x="133" y="295">Spec</text><rect class="box" x="312" y="252" width="211" height="72" rx="6"/><text class="t" x="417" y="295">Output</text><rect class="box" x="595" y="252" width="253" height="72" rx="6"/><text class="t" x="721" y="295">Regenerate</text><path class="ln" d="M248,288 H303" marker-end="url(#ah40)"/><path class="ln" d="M532,288 H586" marker-end="url(#ah40)"/><text class="good sm" x="868" y="280">fixed once</text><text class="good sm" x="868" y="308">fixed for every run</text><path class="ln" d="M440,330 C420,372 250,372 140,332" marker-end="url(#ah40)"/><text class="s" x="329" y="392">the correction goes back up</text></svg>

**If the third revision didn't touch the spec, the spec is dead.**

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Friday</div>

# Before it ships, <em>you have to see it</em>

---

<div class="kicker">Pattern 9 · Vibe-coded intermediary artifacts</div>

## Markdown is the substrate, HTML is the lens

<svg class="dia" style="margin: 89px 0 71px" viewBox="0 0 1152 104"><defs><marker id="ah42" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><rect class="box hl" x="28" y="2" width="267" height="100" rx="8"/><text class="t" x="161" y="46">Markdown</text><text class="s" x="161" y="76">durable · stays</text><path class="ln" d="M303,52 H405" marker-end="url(#ah42)"/><rect class="box" x="413" y="2" width="266" height="100" rx="8"/><text class="t" x="546" y="46">One HTML file</text><text class="s" x="546" y="76">built for one decision</text><path class="ln" d="M687,52 H789" marker-end="url(#ah42)"/><rect class="box dash" x="797" y="2" width="267" height="100" rx="8"/><text class="t" x="930" y="46">Discarded</text><text class="s" x="930" y="76">the decision survives</text></svg>

You build the thing to understand the thing.

---

<div class="kicker">Pattern 9 · Intermediary artifacts</div>

## A small interface for the task at hand

<div class="shots">
<div>

### Print Studio

![print-studio](assets/print-studio.png)

<p class="cap">Arrange images. Preview the page. Print.</p>

</div>
<div>

### Quiz generator

![quiz-generator](assets/quiz-generator.png)

<p class="cap">Turn source material into a practice session.</p>

</div>
</div>

The interface helps you see and use the work.

---

<div class="kicker">Pattern 10 · Session-persisting status files</div>

## The bridge across context windows

<svg class="dia" style="margin: 57px 0 41px" viewBox="0 0 1152 290"><defs><marker id="ah44" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse"><path d="M1,1 L9,5 L1,9 Z"/></marker></defs><rect class="box" x="20" y="6" width="265" height="79" rx="8"/><text class="t" x="152" y="53">Monday's session</text><rect class="box" x="20" y="205" width="265" height="78" rx="8"/><text class="t" x="152" y="251">Tuesday's session</text><path class="ln" d="M293,46 C380,46 400,110 467,110" marker-end="url(#ah44)"/><path class="ln" d="M469,196 C400,196 380,244 295,244" marker-end="url(#ah44)"/><rect class="box hl" x="477" y="62" width="351" height="169" rx="10"/><text class="t big" x="652" y="104">handoff.md</text><text class="s" x="652" y="139">what I was working on</text><text class="s" x="652" y="167">what changed — as file refs</text><text class="s" x="652" y="195">what failed · next steps</text><text class="note ink" x="851" y="126">/create_handoff writes it</text><text class="note ink" x="851" y="170">/resume_handoff reads it</text></svg>

File references, not code snippets — the next agent reads live code.

---

<div class="kicker">Pattern 10 · Session-persisting status files</div>

## A file carries the context forward

<div class="fig fixed">

![handoff](assets/handoff.jpg)

</div>

* What I was working on
* What changed — links to the live files
* What did not work
* What comes next

<p class="cmd"><code>/create_handoff → /resume_handoff</code></p>

---

<div class="kicker">The full week</div>

## The board, complete

<div class="bento">
<div class="cell"><h3>Mon AM</h3><p>Brain dumping</p></div>
<div class="cell"><h3>Mon PM</h3><p>One document</p></div>
<div class="cell"><h3>Tue</h3><p>Composability</p></div>
<div class="cell"><h3>Wed AM</h3><p>Reactions</p></div>
<div class="cell"><h3>Wed PM</h3><p>Priors · note-OS</p></div>
<div class="cell"><h3>Thu</h3><p>Hoarding · fix the spec</p></div>
<div class="cell wide"><h3>Fri</h3><p>The HTML lens · the status handoff</p></div>
</div>

---

<div class="kicker">The honest part</div>

## Five ways this goes wrong

1) The mega-skill, one folder doing everything badly
2) Hand-correcting output, which reproduces the same mistake tomorrow
3) Reporting slop, where volume gets mistaken for insight
4) Trusting the score over your gut while the model grades its own homework
5) Downloading skills from strangers, which is arbitrary instructions running in your session

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

<div class="kicker">Start Monday</div>

# One memo. One folder.

Pick the thing you pasted <em>three times</em> this month.
