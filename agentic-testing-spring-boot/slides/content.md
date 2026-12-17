---
marp: true
theme: pragmatech
title: 'Agentic Testing for Spring Boot'
class: light
paginate: true
transition: pt-fade
header: 'Webinar: Agentic Testing for Spring Boot | 17.12.2026'
footer: '![](../../shared/assets/logo.webp) Philip Riecks · [@rieckpil](https://x.com/rieckpil) · [PragmaTech GmbH](https://pragmatech.digital/)'
style: |
  .roof { display: flex; flex-direction: column; align-items: center; gap: 0; margin-top: 76px; font-family: 'Architects Daughter', cursive; }
  .roof .top { width: 96%; box-sizing: border-box; text-align: center; font-size: 1.15em; padding: 0.4em 0.8em; border: 3px solid var(--pt-heading); background: var(--pt-bg-1); border-radius: 3px; box-shadow: 2px 3px 0 rgba(15,23,42,0.12); position: relative; z-index: 1; }
  .roof .top::before { content: ''; position: absolute; left: -3px; right: -3px; bottom: calc(100% + 3px); height: 72px; background: var(--pt-heading); clip-path: polygon(50% 0, 100% 100%, 0 100%); }
  .roof .top::after { content: ''; position: absolute; left: 22px; right: 22px; bottom: calc(100% + 3px); height: 62px; background: var(--pt-bg-1); clip-path: polygon(50% 0, 100% 100%, 0 100%); }
  .roof .top small { display: block; font-size: 0.6em; color: var(--pt-muted); }
  .roof .pillars { display: flex; justify-content: space-around; width: 90%; }
  .roof .pillar { width: 21%; display: flex; flex-direction: column; align-items: stretch; opacity: 0.4; }
  .roof .pillar::before, .roof .pillar::after { content: ''; display: block; height: 20px; margin: 0 -14px; border: 3px solid var(--pt-heading); background: var(--pt-bg-1); border-radius: 6px 6px 2px 2px; box-shadow: 2px 3px 0 rgba(15,23,42,0.12); }
  .roof .pillar::after { border-radius: 2px 2px 6px 6px; }
  .roof .pillar .plate { box-sizing: border-box; min-height: 215px; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 0.5em 0.4em; border-left: 3px solid var(--pt-heading); border-right: 3px solid var(--pt-heading); background: repeating-linear-gradient(90deg, var(--pt-bg-1) 0 15px, rgba(15,23,42,0.12) 15px 19px); font-size: 0.95em; }
  .roof .pillar .plate > * { background: var(--pt-bg-1); padding: 0 0.35em; }
  .roof .pillar b { font-size: 1.6em; display: block; color: var(--pt-link); }
  .roof .pillar small { display: block; font-size: 0.65em; color: var(--pt-muted); margin-top: 0.3em; }
  .roof .pillar.on { opacity: 1; color: var(--pt-link); }
  .roof .pillar.on::before, .roof .pillar.on::after, .roof .pillar.on .plate { border-color: var(--pt-link); }
  .roof .pillar.on .plate { box-shadow: 0 0 22px rgba(14,165,233,0.35); }
  .roof .pillar.gone { visibility: hidden; }
  .roof .floor { width: 100%; box-sizing: border-box; text-align: center; font-size: 0.9em; padding: 0.3em; border-top: 5px solid var(--pt-heading); margin-top: 0; color: var(--pt-muted); }
  .two { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: stretch; }
  .two .sketch { font-size: 1.4em; padding: 0.9em 0.8em; }
  .two .sketch small { font-size: 0.65em; }
  .bad { border-color: #dc2626 !important; color: #dc2626; }
  .good { border-color: #16a34a !important; color: #16a34a; }
  .big .sketch { font-size: 1.3em; padding: 0.7em 0.8em; }
  .flow.big { gap: 12px; flex-wrap: nowrap; }
  section.boxes ul { display: grid; gap: 22px; margin: 1em 0 0; padding: 0; list-style: none; }
  section.boxes3 ul { grid-template-columns: repeat(3, 1fr); }
  section.boxes4 ul { grid-template-columns: repeat(4, 1fr); }
  section.boxes ul > li { margin: 0; padding: 0.8em 0.6em; min-height: 9.5em; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.3em; text-align: center; font-size: 1.25em; line-height: 1.15; font-family: 'Architects Daughter', cursive; background: #fff; color: var(--pt-link); border: 3px solid var(--pt-link); border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px; box-shadow: 3px 4px 0 rgba(15,23,42,0.14); }
  section.boxes ul > li::before, section.boxes ul > li::marker { content: none; }
  section.boxes ul > li:nth-child(even) { border-radius: 15px 255px 15px 225px / 225px 15px 255px 15px; }
  section.boxes ul > li .icon { font-size: 2em; line-height: 1.1; }
  section.boxes ul > li small { font-size: 0.62em; color: var(--pt-muted); }
  section.boxes4 ul > li { font-size: 1.05em; min-height: 8em; }
---

<!--
Webinar: Thu 17.12.2026, 16:00 UTC (17:00 Berlin), 45 min talk + 15 min Q&A, Zoom, live only.
Script: business-development/sales/funnels/agentic-testing-webinar/script.md
Offer rules: one sentence at the start, one block at minute 45, one reminder at the end.
-->

<!-- _class: light -->
<!-- _paginate: false -->
<!-- _footer: '' -->

<style scoped>
@keyframes pulse { 0%, 100% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.7); opacity: 0.35; } }
@keyframes bob { 0%, 100% { transform: translateY(0) rotate(-0.6deg); } 50% { transform: translateY(-12px) rotate(0.6deg); } }
@keyframes blink { 0%, 80%, 100% { opacity: 0.2; } 40% { opacity: 1; } }
section { justify-content: center; }
.live { display: flex; align-items: center; gap: 0.6em; font-family: 'JetBrains Mono', monospace; letter-spacing: 0.18em; text-transform: uppercase; color: var(--pt-muted); font-size: 0.8em; }
.live .dot { width: 0.9em; height: 0.9em; border-radius: 50%; background: #dc2626; animation: pulse 1.6s ease-in-out infinite; }
h1 { margin: 0.25em 0 0.1em; }
h1 .wait span { animation: blink 1.4s infinite; }
h1 .wait span:nth-child(2) { animation-delay: 0.2s; }
h1 .wait span:nth-child(3) { animation-delay: 0.4s; }
.ask { display: flex; gap: 28px; margin-top: 1.2em; }
.ask .sketch { flex: 1; font-size: 1.35em; padding: 0.9em 0.8em; animation: bob 3.6s ease-in-out infinite; }
.ask .sketch:nth-child(2) { animation-delay: 1.2s; }
.ask .sketch small { font-size: 0.7em; }
p.lead { font-size: 1.1em; margin: 0.3em 0 0; }
</style>

<div class="live"><span class="dot"></span>Live webinar · 17.12.2026</div>

# We are starting soon<span class="wait"><span>.</span><span>.</span><span>.</span></span>

<p class="lead">While you wait, please tell us in the chat:</p>

<div class="ask">
  <div class="sketch accent">🌍 Where are you dialing in from?<small>city or country</small></div>
  <div class="sketch accent">🤖 Your preferred coding agent?<small>Claude Code, Codex, Copilot, Cursor ...</small></div>
</div>

<!--
Notes:
- Waiting slide, show it while people join. Read a few answers aloud from the chat.
- Animations (pulsing dot, floating boxes, blinking dots) only run in the HTML view, not in the PDF.
-->

---

<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

![bg](../../shared/assets/agentic-testing-spring-boot/banner.jpg)

---

<!-- _class: light title -->
<!-- _paginate: false -->
<!-- _header: '' -->

![bg left:33%](../../shared/assets/abstract-blue-left.png)

# Agentic Testing for **Spring Boot**

## Keep up with the code your agent writes

Free live webinar · December 17, 2026

<!--
Notes:
- Welcome. 45 min talk, 15 min Q&A, no recording.
- Say once, in one sentence: there is a small offer at the end.
- Ask in chat: which agent do you use?
-->

---

![bg right:33% fit](../../shared/assets/location.png)

### About Philip

- Software Engineer from Herzogenaurach (HQ of adidas & Puma), Germany 🍻
- Blogging and content creation about testing Java and Spring Boot applications 🍃
- Founder of [PragmaTech GmbH](https://pragmatech.digital/) - **Enabling Developers to Frequently Deliver** Software with **More Confidence**

---

<!-- _class: light -->

## Help Me Understand You Better

![bg right:36% h:420](../../shared/assets/agentic-testing-spring-boot/mentimeter-qr.png)

Go to [menti.com](https://www.menti.com/) and enter the code **0000 0000**.

Please answer **anonymously**. I show the results in a few minutes.

<!--
Notes:
- TODO: create the Menti poll, replace the QR image (shared/assets/agentic-testing-spring-boot/mentimeter-qr.png) and the code.
- Poll ideas (keep it to 3 questions):
  1. Which agent do you use? (Claude Code, Codex, Copilot, Cursor, none)
  2. How much do you trust the tests your agent writes? (scale 1-5)
  3. How did your team treat testing in the past? (core part of the work / afterthought / only for the coverage number)
- Results come back in the "Back to your poll" slide in the why part.
-->

---

<!-- _class: light statement reveal -->

# Which agent do you use?

* Claude Code
* Codex
* GitHub Copilot
* Cursor

<!--
Notes:
- Ask in the Zoom chat. The ideas work for all of them. I use Claude Code.
-->

---

<!-- _class: light section -->

![bg right:33%](../../shared/assets/agentic-testing-spring-boot/abstract-3.jpg)

## Why now

# Why tests matter more than ever

---

<div class="flow big">
  <div class="sketch accent">🤖 Agent<small>writes code in minutes</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">👀 You<small>review is the new bottleneck</small></div>
</div>

<!--
Notes:
- The agent is fast. You cannot read all of it at that speed.
-->

---

<!-- _class: light reveal -->

<div class="flow big">
  <div class="sketch good">✅ 40 tests<small>all green</small></div>
  <div class="arrow">→</div>
  <div class="sketch">🚀 Deploy?<small>Friday, 4 PM</small></div>
</div>

* Would you click the button?

<!--
Notes:
- Story: the agent writes 40 green tests. Pause. Let the chat answer.
-->

---

<!-- _class: light statement -->

# Tests are the **steering wheel** of your agent

---

<!-- _class: light statement -->

# No tests, no agent. Otherwise the agent **goes wild**

<!--
Notes:
- Tests are non-negotiable. Without them nothing stops the agent from breaking things at full speed.
-->

---

<!-- _class: light reveal -->

## Testing was often an afterthought

<div class="flow big">
  <div class="sketch bad">🤷 Did not care<small>"we test later"</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">📋 Copy and paste<small>what others did</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">📊 80% coverage<small>no meaning</small></div>
</div>

* Many teams were already here before the agents

<!--
Notes:
- Be kind: this is normal, not a failure of one team. The pressure was on features.
-->

---

<!-- _class: light reveal -->

## Now the agent makes it worse

<div class="flow big">
  <div class="sketch accent">🤖 Agent suggests<small>tests and code</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">👍 You accept<small>no judgment</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">🛡️ Feeling of safety<small>but it is false</small></div>
</div>

* You cannot judge a test if you never learned what a good one is

<!--
Notes:
- The risk is not the agent. The risk is blind trust plus missing judgment.
-->

---

<!-- _class: light -->

## Back to your poll

<div class="flow big">
  <div class="sketch accent">📊 Your poll results<small>live from Menti</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">🏛️ The three pillars<small>our way out</small></div>
</div>

<!--
Notes:
- TODO: show the live Menti results here (trust in agent tests, how testing was treated).
- Link it: this is why the three pillars matter.
-->

---

<!-- _class: light -->

<style scoped>
.cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; margin-top: 0.9em; }
.card { box-sizing: border-box; padding: 0.8em 0.6em; text-align: center; min-height: 9.2em; display: flex; flex-direction: column; justify-content: center; gap: 0.2em;
  border: 3px solid #dc2626; background: rgba(220, 38, 38, 0.06); border-radius: 14px 14px 14px 14px; box-shadow: 3px 4px 0 rgba(15, 23, 42, 0.12); }
.card .icon { font-size: 2em; line-height: 1.1; }
.card b { font-family: 'Architects Daughter', cursive; font-size: 1.35em; color: #dc2626; font-weight: 400; line-height: 1.1; }
.card small { font-size: 0.72em; color: var(--pt-muted); }
.result { margin-top: 1em; padding: 0.7em 1em; text-align: center; font-family: 'Architects Daughter', cursive; font-size: 1.5em; color: #fff; background: #dc2626; border-radius: 12px; box-shadow: 3px 4px 0 rgba(15, 23, 42, 0.18); }
</style>

## The status quo today

<div class="cards">
  <div class="card"><span class="icon">🤖</span><b>Everyone uses coding agents</b><small>all day, in every team</small></div>
  <div class="card"><span class="icon">🔀</span><b>Many things in parallel</b><small>several sessions at once</small></div>
  <div class="card"><span class="icon">🧠</span><b>Many context switches</b><small>review, prompt, review, prompt</small></div>
  <div class="card"><span class="icon">🐢</span><b>Slow feedback</b><small>builds, tests, CI, review</small></div>
</div>

<div class="result">😬 Shaky confidence in every deployment</div>

<!--
Notes:
- Same red-box idea as the status quo section on pragmatech.digital.
- Everyone uses coding agents, works on several things at once, switches context all the time, and waits on slow feedback. The result: nobody feels safe when deploying.
-->

---

<!-- _class: light -->

<style scoped>
@keyframes chipGood {
  0% { transform: translateX(0); opacity: 0; background: #38bdf8; }
  5% { opacity: 1; }
  80% { transform: translateX(830px); opacity: 1; background: #38bdf8; }
  88% { transform: translateX(830px); opacity: 1; background: #16a34a; }
  96% { transform: translateX(830px); opacity: 0; background: #16a34a; }
  100% { transform: translateX(0); opacity: 0; }
}
@keyframes chipBad {
  0% { transform: translateX(0); opacity: 0; background: #38bdf8; }
  5% { opacity: 1; }
  45% { transform: translateX(445px); opacity: 1; background: #38bdf8; }
  52% { transform: translateX(445px); opacity: 1; background: #dc2626; }
  62% { transform: translateX(445px); opacity: 1; background: #dc2626; }
  92% { transform: translateX(0); opacity: 1; background: #dc2626; }
  98% { transform: translateX(0); opacity: 0; background: #dc2626; }
  100% { transform: translateX(0); opacity: 0; }
}
@keyframes reason { 0%, 48% { opacity: 0; } 54%, 64% { opacity: 1; } 72%, 100% { opacity: 0; } }
@keyframes glow { 0%, 100% { box-shadow: 3px 4px 0 rgba(15,23,42,0.14); } 50% { box-shadow: 0 0 24px rgba(14,165,233,0.55); } }
.engine { position: relative; width: 1120px; height: 250px; margin: 0.6em 0 0; font-family: 'Architects Daughter', cursive; }
.engine .track { position: absolute; left: 130px; right: 140px; top: 124px; height: 4px; background: var(--pt-muted); opacity: 0.35; }
.engine .box { position: absolute; top: 80px; height: 90px; box-sizing: border-box; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; font-size: 1.05em; line-height: 1.1;
  background: #fff; border: 3px solid var(--pt-link); color: var(--pt-link); border-radius: 12px; box-shadow: 3px 4px 0 rgba(15,23,42,0.14); z-index: 1; }
.engine .box small { font-size: 0.62em; color: var(--pt-muted); margin-top: 0.2em; }
.engine .src { left: 0; width: 130px; border-color: var(--pt-heading); color: var(--pt-heading); }
.engine .chk { width: 160px; animation: glow 3s ease-in-out infinite; }
.engine .c1 { left: 190px; }
.engine .c2 { left: 385px; animation-delay: 0.5s; }
.engine .c3 { left: 580px; animation-delay: 1s; }
.engine .c4 { left: 775px; animation-delay: 1.5s; }
.engine .prod { left: 980px; width: 140px; border-color: #16a34a; color: #16a34a; }
.engine .chip { position: absolute; left: 140px; width: 150px; height: 26px; line-height: 26px; text-align: center; font-family: 'JetBrains Mono', monospace; font-size: 12px; color: #fff; border-radius: 13px; z-index: 3; opacity: 0; box-shadow: 0 2px 6px rgba(15,23,42,0.3); }
.engine .chip.good { top: 40px; animation: chipGood 12s linear infinite; }
.engine .chip.bad { top: 188px; animation: chipBad 12s linear infinite 6s; }
.engine .why { position: absolute; left: 560px; top: 218px; width: 200px; white-space: nowrap; text-align: center; color: #dc2626; font-size: 1.05em; opacity: 0; animation: reason 12s linear infinite 6s; }
.legend { display: flex; gap: 2em; margin-top: 0.4em; font-size: 0.95em; }
.legend .g { color: #16a34a; font-weight: 600; }
.legend .r { color: #dc2626; font-weight: 600; }
</style>

## The goal: a **Fast Feedback Engine**

<div class="engine">
  <div class="track"></div>
  <div class="box src">👩‍💻 + 🤖<small>developers and agents</small></div>
  <div class="box chk c1">Local verification</div>
  <div class="box chk c2">Tests</div>
  <div class="box chk c3">Regression</div>
  <div class="box chk c4">Standards</div>
  <div class="box prod">🚀 Production</div>
  <div class="chip good">feat: payment retry</div>
  <div class="chip bad">feat: discount rules</div>
  <div class="why">regression found</div>
</div>

<div class="legend"><span class="g">Good change: straight to production</span><span class="r">Failing change: back to its author, with the reason</span></div>

<!--
Notes:
- Same idea as the Fast Feedback Engine animation on pragmatech.digital: changes from developers and agents run through local verification, tests, regression and standards.
- The animation only runs in the HTML view. In the PDF you see the static layout.
- North star: confidence in every commit.
-->

---

<!-- _class: light -->

<style scoped>
.roof { margin-top: 112px; }
.roof .floor { display: none; }
</style>

<div class="roof">
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar on"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar on"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
  </div>
  <div class="floor">your codebase</div>
</div>

<!--
Notes:
- The agent gives you the roof, the speed. Three pillars decide if it stays up.
- This is our agenda: three pillars, three parts.
-->

---

<!-- _class: light -->

<div class="roof">
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

![bg right:33% hue-rotate:-75deg](../../shared/assets/agentic-testing-spring-boot/abstract-check.jpg)

## Pillar 1

# Trustworthy Tests

Can I believe green?

---

<!-- _class: light reveal -->

<style scoped>
ul { display: grid; grid-template-columns: repeat(3, 1fr); gap: 56px; margin: 1.2em 0 0; padding: 0; list-style: none; }
ul > li {
  position: relative; margin: 0; padding: 0.8em 0.6em; min-height: 11em;
  display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.3em;
  text-align: center; font-size: 1.35em; line-height: 1.15;
  font-family: 'Architects Daughter', cursive;
  background: #fff; color: var(--pt-heading);
  border: 3px solid var(--pt-heading);
  border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px;
  box-shadow: 3px 4px 0 rgba(15, 23, 42, 0.14);
}
ul > li::before, ul > li::marker { content: none; }
ul > li:nth-child(2) { border-color: #dc2626; color: #dc2626; border-radius: 15px 255px 15px 225px / 225px 15px 255px 15px; }
ul > li:nth-child(3) { border-color: #16a34a; color: #16a34a; }
ul > li:not(:last-child)::after { content: '→'; position: absolute; right: -46px; top: 50%; transform: translateY(-50%); font-size: 1.5em; color: var(--pt-link); }
ul > li .icon { font-size: 2em; line-height: 1.1; }
ul > li small { font-size: 0.65em; color: var(--pt-muted); }
</style>

## Generated tests feel safe

* <span class="icon">🤖</span>Generated tests<small>tons of green</small>
* <span class="icon">😌</span>Sense of safety<small>but it is not safety</small>
* <span class="icon">🎯</span>Confidence in every commit<small>the real goal. It needs more than tons of tests: automation, standards, fast feedback</small>

<!--
Notes:
- Generated tests give a feeling of safety. A feeling is not the same as safety.
- The goal is confidence in every commit. Tests are one part: the rest is automation (CI, checks like oasdiff, mutation testing), standards and fast feedback.
- This leads into the next slides: what makes a test trustworthy.
-->

---

<!-- _class: light reveal boxes boxes4 -->

## What builds confidence in green tests?

* <span class="icon">🧠</span>Know how to test a Spring Boot app<small>this talk</small>
* <span class="icon">🐤</span>Canary testing in production<small>a few users first</small>
* <span class="icon">🚩</span>Feature flags<small>ship dark, switch on later</small>
* <span class="icon">🚀</span>Fast deployments<small>small, frequent releases</small>
* <span class="icon">↩️</span>Rollback procedures<small>undo in minutes</small>
* <span class="icon">🚧</span>Additional quality gates<small>static analysis, API checks, mutation</small>
* <span class="icon">➕</span>And more ...<small>observability, alerts, reviews</small>

<!--
Notes:
- Green tests alone do not give confidence. The first box is what this talk is about. The rest surrounds the tests: how you ship and how you recover.
- Canary testing in production: roll out to a small share of traffic first.
- Feature flags: deploy code switched off, enable it step by step.
- Fast deployments and rollback procedures: a bad change costs minutes, not days.
- Quality gates: static analysis, API compatibility checks (oasdiff, next slides), mutation testing.
-->

---

<!-- _class: light reveal boxes boxes3 -->

## My defaults for every project

* <span class="icon">🧩</span>Basic skill setup<small>teach the agent proper tests</small>
* <span class="icon">🔍</span>oasdiff in the pipeline<small>no silent API changes</small>
* <span class="icon">🧬</span>Mutation testing<small>do the tests prove anything?</small>

<!--
Notes:
- Three things I add to every Spring Boot project that works with agents.
- Next: the skill setup, then oasdiff, then mutation testing.
-->

---

<!-- _class: light -->

## Teach the agent: a skill is a Markdown file

```text
.claude/skills/
├── spring-boot-testing/         the router, the entry point
└── unit-testing/
    ├── SKILL.md                 trigger, project knobs, scope, rules, workflow
    └── references/
        ├── testing-standards.md rules with IDs and severity
        └── examples.md          good and bad pairs
```

Plain files in your repository. Every agent session gets the same rules.

<!--
Notes:
- Skills are Markdown files in the repo. No tool to buy, no lock-in. Works with Claude Code, Codex, Copilot and Cursor.
- Keep CLAUDE.md or AGENTS.md short and point to the skills: the skills load only when tests are written.
- Source of the structure: the prompt-it-right talk, skills block.
-->

---

<!-- _class: light -->

<style scoped>
.router { display: flex; flex-direction: column; align-items: center; gap: 6px; margin-top: 0.3em; font-family: 'Architects Daughter', cursive; }
.router .top { display: flex; align-items: center; gap: 14px; }
.router .top .sketch { font-size: 1em; padding: 0.5em 0.9em; }
.router .top .arrow { font-size: 1.6em; color: var(--pt-link); }
.router .down { font-size: 1.1em; color: var(--pt-link); }
.router .kids { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; width: 100%; }
.router .kids .sketch { font-size: 0.8em; padding: 0.45em 0.3em; }
.router .kids .sketch small { font-size: 0.7em; }
</style>

## The router skill: one entry point

<div class="router">
  <div class="top">
    <div class="sketch">🤖 Agent<small>write a test</small></div>
    <div class="arrow">→</div>
    <div class="sketch accent">🧭 spring-boot-testing<small>the router, the only skill the tool lists</small></div>
  </div>
  <div class="down">↓ opens the right child skill by path</div>
  <div class="kids">
    <div class="sketch accent">unit-testing<small>plain classes, no Spring</small></div>
    <div class="sketch accent">slice-testing<small>JPA, JSON, HTTP clients</small></div>
    <div class="sketch accent">slice-web-testing<small>controllers, security</small></div>
    <div class="sketch accent">integration-testing<small>one journey, real HTTP</small></div>
    <div class="sketch accent">testcontainers-setup<small>fast and reusable</small></div>
    <div class="sketch accent">e2e-ui-testing<small>few browser journeys</small></div>
    <div class="sketch good">test-setup-review<small>review, read-only</small></div>
  </div>
</div>

<!--
Notes:
- The router is the only skill the tool lists. It decides the test type before the agent writes a line, then opens the matching child skill by path. This keeps the context small and the choice consistent.
- Children: unit, slice, slice web, integration, Testcontainers setup, e2e UI, plus a read-only review skill.
- The full library is part of the course pitch at the end.
-->

---

<!-- _class: light -->

## The description is the trigger

```yaml
---
name: unit-testing
description: Write, review or refactor unit tests for Spring Boot
  classes ... without a Spring context. Use when the user asks for
  a unit test, mentions JUnit, Mockito or AssertJ ... Not for
  @SpringBootTest, slice tests or Testcontainers ...
---
```

Write it like a routing rule: when to use it, and when **not** to.

<!--
Notes:
- The frontmatter is what the agent sees first. A precise "Use when ... Not for ..." keeps the skills from overlapping.
-->

---

<!-- _class: light -->

## Rules with IDs and severity

```text
[U1-H]   no Spring context in a unit test
[U2-H]   time from an injected Clock, never now()
[T7-H]   a failure message on every assertion
[T27-H]  bounded waits, never Thread.sleep
```

Severity: **C** blocks, **H** must fix, **M** fix or justify, **L** mention only.

<!--
Notes:
- The agent reports the rule IDs, so you see which rule fired and why.
- Project knobs (assertion library, build commands, parallel mode) live in a small table in SKILL.md. Only that table changes per project.
- Good and bad example pairs in examples.md teach the style better than rules alone.
-->

---

<!-- _class: light -->

## Comprehensive: spot the breaking API change

![center h:330](../../shared/assets/agentic-testing-spring-boot/oasdiff-changelog.png)

**oasdiff** compares the OpenAPI spec on `main` with the spec of your pull request: a readable changelog right in the PR.

<!--
Notes:
- Story: the agent renames one DTO field (email -> emailAddress). Code compiles, the tests are green because the agent updated them too, 40 changed files. Would you spot it in the review?
- The OpenAPI spec is generated from the code, so every API change shows up there.
- oasdiff changelog main.yaml pr.yaml -f html. The red icon marks the breaking change.
-->

---

<!-- _class: light -->

## Comprehensive: a check that turns red

![center h:330](../../shared/assets/agentic-testing-spring-boot/oasdiff-breaking.png)

`oasdiff breaking --fail-on ERR` fails the build on a breaking change. One limit: it shows **what** changed, not **who** it breaks. Pair it with **consumer-driven contracts**.

<!--
Notes:
- The diff shows the change, the contracts name the consumer that relies on it.
- Both screenshots are real oasdiff 1.42.0 output for a renamed DTO field.
-->

---

<!-- _class: light -->

## Mutation testing by example

```java
boolean isAdult(int age) {
  return age >= 18;
}

@Test
void adultIsAdult() {
  assertThat(isAdult(30)).isTrue();
}
```

Line coverage: **100%**. The test is green. But what if `>=` becomes `>`?

<!--
Notes:
- A tiny method and one test. JaCoCo says 100% line coverage and the build is green.
- Question to the audience: would this test notice a bug at the boundary (age 18)? No.
- Next slide: what PIT does, step by step.
-->

---

<!-- _class: light reveal -->

<style scoped>
ul { list-style: none; margin: 0.6em 0 0; padding: 0; display: flex; flex-direction: column; gap: 14px; }
ul > li { display: grid; grid-template-columns: 44px 2.1fr 0.9fr; align-items: center; gap: 14px; margin: 0; padding: 0.55em 0.9em; font-size: 0.88em; line-height: 1.25;
  background: #fff; border: 3px solid var(--pt-link); border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px; box-shadow: 3px 4px 0 rgba(15, 23, 42, 0.14); }
ul > li::before, ul > li::marker { content: none; }
ul > li .n { font-family: 'Architects Daughter', cursive; font-size: 2em; color: var(--pt-link); text-align: center; }
ul > li .t { font-family: 'Architects Daughter', cursive; font-size: 1.15em; }
ul > li .r { font-family: 'Architects Daughter', cursive; font-size: 1.15em; color: var(--pt-muted); text-align: center; }
ul > li:nth-child(3) { border-color: #dc2626; }
ul > li:nth-child(3) .n, ul > li:nth-child(3) .r { color: #dc2626; }
ul > li:nth-child(4) { border-color: #16a34a; }
ul > li:nth-child(4) .n, ul > li:nth-child(4) .r { color: #16a34a; }
</style>

## What PIT does, step by step

* <span class="n">1</span><span class="t">🧬 PIT mutates the code: `age >= 18` becomes `age > 18`</span><span class="r">a mutant is born</span>
* <span class="n">2</span><span class="t">🧪 PIT runs the tests: `isAdult(30)` is still `true`</span><span class="r">the tests stay green</span>
* <span class="n">3</span><span class="t">❌ Nobody checks age 18: the mutant survived</span><span class="r">the test proves little</span>
* <span class="n">4</span><span class="t">✅ Add a boundary test: `isAdult(18)` must be `true`</span><span class="r">the mutant fails: killed</span>

<!--
Notes:
- Step 1: PIT changes the bytecode, here the operator. Step 2: it runs only the tests that cover this class. The test with age 30 still passes.
- Step 3: surviving mutant = a gap. The line was covered, but no test checks the boundary.
- Step 4: with the new test, the mutant fails the test and is killed. Real PIT mutators: conditionals boundary, negated conditionals, return values, removed calls.
- Agent loop: the agent reads the surviving mutants and writes the missing tests.
-->

---

<!-- _class: light reveal boxes boxes3 -->

## Mutation testing: start with the new code

* <span class="icon">🆕</span>Only the new code<small>changed lines per PR</small>
* <span class="icon">🧱</span>Not the whole code base<small>too slow and too noisy at once</small>
* <span class="icon">🤖</span>Close the loop<small>the agent fixes the surviving mutants</small>

<!--
Notes:
- Do not introduce mutation testing for a whole large code base at once: the run takes long and the list of survivors is too big to act on.
- Start with the new and changed code only, like the "new code" setting in SonarQube. Every pull request then pays only for its own changes.
- Technical detail: PIT Maven plugin with ./mvnw test-compile org.pitest:pitest-maven:mutationCoverage -DwithHistory keeps a history file and only re-checks what changed. Cache the history file in CI. Check the exact options (withHistory, historyInputFile, historyOutputFile) against the PIT docs.
- Agent loop: the agent writes a green test, PIT lists the survivors, the agent fixes the tests. Idea: a reviewer agent (test-setup-review skill) as a second check.
-->

---

<!-- _class: light -->

<div class="roof">
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar on"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

![bg right:33%](../../shared/assets/agentic-testing-spring-boot/abstract-2.jpg)

## Pillar 2

# Make one run cheap

---

<!-- _class: light reveal boxes boxes3 -->

## The shorter the build, the better

* <span class="icon">🐢</span>Slow builds<small>x every agent loop</small>
* <span class="icon">🎲</span>Flaky tests<small>nobody trusts red</small>
* <span class="icon">💥</span>The flow is gone<small>you and the agent wait</small>

<!--
Notes:
- Each slow build slows down each feedback loop of the agent. Flaky tests make it worse: the agent retries or "fixes" a test that was never wrong.
- Slow builds and flakiness kill the flow. How do we get there?
-->

---

<!-- _class: light reveal boxes boxes3 -->

## How to get there? Speed up the test runs

* <span class="icon">🖥️</span>More hardware<small>locally and in CI</small>
* <span class="icon">🧵</span>Test parallelization<small>use all cores</small>
* <span class="icon">♻️</span>Context caching<small>the hidden gem in Spring</small>

<!--
Notes:
- Option 1, hardware: bigger CI runners, more cores locally. Simple and it works, but it costs money and does not fix a wasteful suite.
- Option 2 and 3 are Spring-specific: parallelization and context caching.
- Deep dive on caching: the-need-for-speed talk.
-->

---

<!-- _class: light -->

## Test parallelization: easy for unit tests

```properties
# src/test/resources/junit-platform.properties
junit.jupiter.execution.parallel.enabled = true
junit.jupiter.execution.parallel.mode.default = concurrent
```

Unit tests share nothing, so they just run in parallel.

<!--
Notes:
- JUnit 5 runs test classes and methods in parallel with two properties. Unit tests work out of the box because they share no state.
- Next slide: integration tests are the hard part.
-->

---

<!-- _class: light reveal -->

## Test parallelization: hard for integration tests

<div class="flow big">
  <div class="sketch bad">🗃️ Test data setup<small>tests collide on rows</small></div>
  <div class="sketch bad">🔌 Shared resources<small>DB, ports, containers</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">✅ Doable<small>when you know how to set it up</small></div>
</div>

* Unique data per test and isolated shared resources make it work

<!--
Notes:
- Hard for integration tests: data setup (fixed IDs, shared tables, cleanup between tests) and resource sharing (one DB, one Testcontainer, fixed ports).
- Solvable now: the agent does the tedious refactoring (unique data per test, no cleanup, no shared mutable state) when a skill tells it the rules.
- Enable with junit.jupiter.execution.parallel.enabled=true in junit-platform.properties.
-->

---

<!-- _class: light reveal boxes boxes3 -->

## External resources: manage them properly

* <span class="icon">🐳</span>One container per build<small>not one per test class</small>
* <span class="icon">♻️</span>Share and reuse<small>static container, @ServiceConnection, reuse locally</small>
* <span class="icon">🧹</span>Isolate the data, not the container<small>unique data per test, no restarts</small>

<!--
Notes:
- Testcontainers (database, broker, LocalStack) are a big part of a slow integration suite: every container start costs seconds, and a new container per test class multiplies it.
- Start the container once per build and share it across the test classes. Spring Boot @ServiceConnection wires it without extra properties. Reusable containers speed up local runs.
- Parallel tests share the container, so isolate the data per test (unique IDs, own tenant or schema) instead of restarting the container.
- Agents tend to start a container per test class unless the skill says otherwise: that is why the testcontainers-setup skill exists.
-->

---

<!-- _class: light reveal -->

## Context caching: the hidden gem

<div class="flow big">
  <div class="sketch">🧪 Test class<small>its Spring configuration</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">🔑 Cache key<small>same configuration</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">⚡ Reuse<small>or a new, slow context</small></div>
</div>

* One small difference between two tests = one more context start

<!--
Notes:
- Spring caches the ApplicationContext across test classes. The key is the merged configuration of the test.
- Same configuration: instant reuse. One difference (a @MockitoBean, a property, @DirtiesContext): a new context, often 5 to 30 seconds.
- Agents create such differences all the time without noticing. Next: how to see and guard it.
-->

---

<!-- _class: light reveal -->

## Spring Test Profiler: track your context count

<div class="flow big">
  <div class="sketch">🧪 Test run</div>
  <div class="arrow">→</div>
  <div class="sketch accent">🔍 Spring Test Profiler<small>contextsCreated</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">🚨 CI fails<small>more than X contexts</small></div>
</div>

* A new `@DirtiesContext` or `@MockitoBean` mix = a new context
* The agent cannot silently add context number X+1

<!--
Notes:
- Spring Test Profiler writes target/spring-test-profiler/results.json with contextsCreated.
- CI step: compare contextsCreated with the pinned number (jq plus a small shell check) and fail the build when it grows.
- Agents add a new @MockitoBean or @DirtiesContext without thinking about it. The guard catches this in the PR.
- Deep dive: the-need-for-speed talk. Repo: PragmaTech-GmbH/spring-test-profiler.
-->

---

<!-- _class: light -->

<div class="roof">
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar on"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

![bg right:33%](../../shared/assets/agentic-testing-spring-boot/abstract-4.jpg)

## Pillar 3

# Short feedback cycles

---

<div class="two">
  <div class="sketch">⚡ Fast tests<small>a property of the suite</small></div>
  <div class="sketch accent">🎯 Short feedback cycle<small>a property of the workflow</small></div>
</div>

<!--
Notes:
- Fast tests make a run cheap. A short feedback cycle makes you use that run at the right moment.
- Example: 20 s suite only on CI after the PR = fast, but long cycle.
- Example: 5 min suite + hook that runs 3 affected tests in 4 s after each edit = short cycle.
-->

---

<!-- _class: light reveal -->

## Local: a hook after each edit

<div class="flow big">
  <div class="sketch">✏️ Agent edits<small>a file</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">🪝 Hook<small>affected tests</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">4 s<small>result</small></div>
</div>

* Seconds, not minutes

---

<!-- _class: light reveal -->

## CI: same command, fail fast

<div class="flow big">
  <div class="sketch">🔀 Pull request</div>
  <div class="arrow">→</div>
  <div class="sketch accent">⚙️ Parallel, cached</div>
  <div class="arrow">→</div>
  <div class="sketch good">📋 Agent reads failure</div>
</div>

* Same command as local

---

<!-- _class: light reveal -->

## Local: one environment per agent session

<div class="flow big">
  <div class="sketch">🌳 Worktree<small>own code</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">🐳 Docker Compose<small>own app, DB, ports</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">🪝 Hook starts it<small>no port clashes</small></div>
</div>

* Parallel sessions do not fight over port 8080 or one database

<!--
Notes:
- Blog post: pragmatech.digital/blog/composable-docker-environment-per-claude-code-session
- Git worktrees give each session its own code, not its own running app. Sessions compete for ports and share one database.
- Idea: a SessionStart hook starts a Compose environment per worktree in the background. Each worktree claims a slot that sets its ports. A status line shows where it runs. A hook removes it with the worktree.
- High level only. Cost: more hardware.
-->

---

<!-- _class: light -->

<style scoped>
.row { margin-top: 0.5em; align-items: center; }
.row .sketch { font-size: 1em; padding: 0.5em 0.7em; }
.row > .sketch:first-child { flex: 0 0 210px; }
.row > .arrow { flex: 0 0 auto; }
.slot { flex: 1; display: flex; align-items: center; gap: 14px; padding: 0.6em 0.8em; border: 3px dashed var(--pt-link); border-radius: 14px; background: rgba(2, 132, 199, 0.05); position: relative; }
.slot .tag { position: absolute; top: -0.85em; left: 0.8em; background: #fff; padding: 0 0.5em; font-family: 'Architects Daughter', cursive; font-size: 0.8em; color: var(--pt-link); }
.slot .sketch { flex: 1; }
.needs { display: flex; gap: 14px; margin-top: 1em; }
.needs .sketch { flex: 1; font-size: 0.85em; padding: 0.5em 0.5em; }
</style>

## Spring PetClinic locally: what it takes

<div class="flow big row">
  <div class="sketch">🌳 Worktree 1<small>own code</small></div>
  <div class="arrow">→</div>
  <div class="slot"><span class="tag">🐳 Compose slot 1</span><div class="sketch accent">☕ PetClinic<small>:8001</small></div><div class="sketch accent">🐘 PostgreSQL<small>:15001</small></div></div>
</div>

<div class="flow big row">
  <div class="sketch">🌳 Worktree 2<small>own code</small></div>
  <div class="arrow">→</div>
  <div class="slot"><span class="tag">🐳 Compose slot 2</span><div class="sketch accent">☕ PetClinic<small>:8002</small></div><div class="sketch accent">🐘 PostgreSQL<small>:15002</small></div></div>
</div>

<div class="needs">
  <div class="sketch good">📄 compose.yaml<small>every port is a variable</small></div>
  <div class="sketch good">📜 One script<small>claims a slot, up, status, down</small></div>
  <div class="sketch good">🪝 SessionStart hook<small>starts it in the background</small></div>
</div>

<!--
Notes:
- Each worktree claims a slot. The slot sets all host ports (blog scheme: app 8000+slot, Postgres 15000+slot). No container_name, so Compose projects do not clash.
- What it takes: a compose file with variable ports, one small script with the logic, and a hook that starts the environment when the session starts. A hook removes it when the worktree goes.
- Ports in the diagram are illustrative, derived from the blog post scheme.
- Blog: pragmatech.digital/blog/composable-docker-environment-per-claude-code-session
-->

---

<!-- _class: light reveal -->

## Local: the agent checks the real app

<div class="flow big">
  <div class="sketch">🤖 Agent<small>changes the code</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">🎭 Playwright MCP<small>clicks through the UI</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">🐳 Its own environment<small>real running system</small></div>
</div>

* Not only green tests: the agent sees the feature work

<!--
Notes:
- A local Playwright MCP server lets the agent drive a browser against the app from its own environment.
- Keep it high level: no setup details. The environment from the previous slide makes this safe for parallel sessions.
-->

---

<!-- _class: light -->

<div class="roof">
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar on"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar on"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
  </div>
  <div class="floor">your codebase</div>
</div>

<!--
Notes:
- Summary: three pillars hold the speed of your agent. Trustworthy tests, fast tests, short feedback.
- Ask: which pillar is the weakest in your project? Answer in the chat.
-->

---

<!-- _class: light statement -->

# The agent gives you speed. The **three pillars** keep the roof up.

---

<!-- _class: light reveal -->

## Do this on Monday

1. Run the suite, measure the time
2. Tell the agent the fast command
3. Add a hook for affected tests
4. Run mutation testing on one module
5. Add a reviewer agent for tests

<!--
Notes:
- Free takeaway: the checklist or the skill blueprint.
-->

---

<!-- _class: light statement -->

# Your life insurance for agentic development: the **Fast Feedback Engine**

<!--
Notes:
- From pragmatech.digital: "a fast and comprehensive safety net, inside your code and your pipeline." North star: confidence in every commit.
- When AI generates code by the bucket, the bottleneck moves from writing it to verifying it.
-->

---

<!-- _class: light quote -->

> I've applied them across **5 repositories** with different Java and Spring Boot versions, and the results were very good in all of them.

Alex, Distinguished Engineer at a Brazilian bank · early course feedback

<!--
Notes:
- Real feedback from an early course reader. Do not oversell, read it calmly.
- More from the same message: the skills held up consistently across very different codebases (this impressed them most), and they walked peers at their company through the skills, with very positive feedback.
- Attribution: first name and role only, the bank is not named.
-->

---

<!-- _class: light section -->

![bg right:33%](../../shared/assets/agentic-testing-spring-boot/abstract-5.jpg)

## The course

# Agentic Spring Boot Testing

<!--
Notes:
- Calm block, 3-4 minutes. Page: pragmatech.digital/agentic-spring-boot-testing-course
- Online course plus the Skill Library you tailor to your project. Works with Claude Code, Codex, Copilot and Cursor.
-->

---

<!-- _class: light reveal -->

<style scoped>
.sketch { padding: 0.45em 0.5em; font-size: 0.95em; }
.two { gap: 14px; }
ul { margin-top: 0.4em; }
</style>

## The Skill Library: 7 skills

<div class="two">
  <div class="sketch accent">🧱 unit-testing<small>fast, no context bloat</small></div>
  <div class="sketch accent">🍰 slice-testing<small>right-sized contexts</small></div>
  <div class="sketch accent">🌐 slice-testing-webmvc<small>web layer, @WebMvcTest</small></div>
  <div class="sketch accent">🔗 integration-testing<small>full context, still fast</small></div>
  <div class="sketch accent">🧭 e2e-testing<small>stable end-to-end flows</small></div>
  <div class="sketch accent">🐳 testcontainers-setup<small>real infra, reused containers</small></div>
</div>

* Plus **test-setup-reviewer**: flags test anti-patterns for you

<!--
Notes:
- Plain Markdown SKILL.md files. You own them, no vendor lock-in, no subscription.
- Works with Claude Code, Codex, GitHub Copilot, Cursor and any skill-aware agent. Maven and Gradle, Spring Boot 3 and 4.
-->

---

<!-- _class: light reveal -->

## Inside every skill

<div class="flow big">
  <div class="sketch accent">📏 Hard requirements<small>one test type per concern</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">⚡ Parallel by default<small>one cached context per build</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">✅ Good and bad examples<small>from the PetClinic suite</small></div>
</div>

* The agent picks the right test type **before** it writes a line

<!--
Notes:
- Each SKILL.md: Hard requirements, Parallel by default, Example, References.
- Enforces testing standards, best practices (no @SpringBootTest by default), minimum overhead (LSP navigation) and parallelizability.
- The skills are tailored per project: that is the variable part.
-->

---

<!-- _class: light metrics -->

## Same agent, same app: without and with skills

- **5 / 12** meaningful tests, **38.4 s** without skills
- **8 / 8** meaningful tests, **4.1 s** with skills
- **~9x** faster

<!--
Notes:
- Illustrative: from a single local run on Spring PetClinic. Say so out loud, do not oversell.
- Without skills: 12 tests, 5 of 12 with meaningful assertions, 38.4 s. With skills: 8 tests, 8 of 8 meaningful, 4.1 s.
-->

---

<!-- _class: light reveal -->

## What you learn

<div class="flow big">
  <div class="sketch">🚧 Why AI tests<small>are bad by default</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">🧰 Build the harness<small>CLAUDE.md, AGENTS.md, skills</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">⚡ Fast daily workflow<small>TDD, PRs, maintenance</small></div>
</div>

* 6 modules, 25 video lessons, about 3 hours, hands-on in Spring PetClinic

<!--
Notes:
- Modules: 1 Why AI tests are bad by default. 2 Building the harness. 3 The Skill Library applied to PetClinic. 4 Making the suite fast. 5 The daily workflow. 6 Wrap-up with a checklist for your team.
- Insights: context starvation, the four default failures, slice first, one context per build, the reviewer loop, harness over prompts.
- Prerequisite: you have written Spring Boot tests before. Not a prompt-engineering course.
-->

---

<!-- _class: light -->

## Webinar offer: 24 hours only

<div class="flow big">
  <div class="sketch accent">🎓 Course or Bundle<small>30% off for 24 hours</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">📞 1:1 video call<small>1 hour, first 10 buyers</small></div>
</div>

<!--
Notes:
- 30% off the Course Edition (329 EUR list, 1 seat) and the Bundle Edition (490 EUR list, 1 seat, adds Masterclass, TDD and Mockito courses). Regional discount is already included on top. Say the final prices from the checkout page.
- 1:1 call: 1 hour on your setup, a problem at work or your test strategy. Worth 199 EUR. Included for the first 10 buyers of Course or Bundle in the next 24 hours.
- Say the end time in UTC and Berlin time. Put the link in the chat.
- Who it is not for: no Spring Boot testing basics yet (start with the Bundle) or not willing to let an agent touch your tests.
- 60-day money-back guarantee: one email, no questions asked. 12 months of skill updates.
- If today was enough, that is fine too.
-->

---

<!-- _class: light closing -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

![bg right:33%](../../shared/assets/end.jpg)

# Thank you!

Questions?

The **Spring Boot Testing Newsletter**: best practices, recipes and quick wins in your inbox - **rieckpil.de/newsletter**

![h:170](../../shared/assets/newsletter-signup-qr.png)

- [LinkedIn: linkedin.com/in/rieckpil](https://www.linkedin.com/in/rieckpil)
- [Mail: philip@pragmatech.digital](mailto:philip@pragmatech.digital)
