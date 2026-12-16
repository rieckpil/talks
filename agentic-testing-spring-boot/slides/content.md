---
marp: true
theme: pragmatech
title: 'Agentic Testing for Spring Boot'
class: light
paginate: true
transition: pt-fade
header: 'Agentic Testing for Spring Boot · Live Webinar · 17.12.2026'
footer: '![](../../shared/assets/logo.webp) Philip Riecks · [@rieckpil](https://x.com/rieckpil) · [PragmaTech GmbH](https://pragmatech.digital/)'
style: |
  .roof { display: flex; flex-direction: column; align-items: center; gap: 0; margin-top: 0.2em; font-family: 'Architects Daughter', cursive; }
  .roof .top { width: 92%; box-sizing: border-box; text-align: center; font-size: 1.3em; padding: 0.55em 0.8em; border: 3px solid var(--pt-heading); background: var(--pt-bg-1); border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px; box-shadow: 2px 3px 0 rgba(15,23,42,0.12); transform: rotate(-0.4deg); position: relative; z-index: 1; }
  .roof .top small { display: block; font-size: 0.6em; color: var(--pt-muted); }
  .roof .pillars { display: flex; justify-content: space-between; width: 84%; gap: 24px; }
  .roof .pillar { flex: 1; box-sizing: border-box; text-align: center; font-size: 1.05em; padding: 1.3em 0.6em 1.1em; border: 3px solid var(--pt-heading); border-top: none; background: var(--pt-bg-1); border-radius: 4px 4px 20px 14px / 4px 4px 14px 20px; box-shadow: 2px 3px 0 rgba(15,23,42,0.12); min-height: 190px; display: flex; flex-direction: column; justify-content: center; opacity: 0.45; }
  .roof .pillar b { font-size: 1.7em; display: block; color: var(--pt-link); }
  .roof .pillar small { display: block; font-size: 0.65em; color: var(--pt-muted); margin-top: 0.4em; }
  .roof .pillar.on { opacity: 1; border-color: var(--pt-link); color: var(--pt-link); box-shadow: 0 0 0 4px rgba(14,165,233,0.18), 2px 3px 0 rgba(15,23,42,0.12); }
  .roof .pillar.gone { visibility: hidden; }
  .roof .floor { width: 100%; box-sizing: border-box; text-align: center; font-size: 0.9em; padding: 0.35em; border-top: 5px solid var(--pt-heading); margin-top: 0; color: var(--pt-muted); }
  .two { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: stretch; }
  .two .sketch { font-size: 1.4em; padding: 0.9em 0.8em; }
  .two .sketch small { font-size: 0.65em; }
  .bad { border-color: #dc2626 !important; color: #dc2626; }
  .good { border-color: #16a34a !important; color: #16a34a; }
  .big .sketch { font-size: 1.3em; padding: 0.7em 0.8em; }
  .flow.big { gap: 12px; flex-wrap: nowrap; }
---

<!--
Webinar: Thu 17.12.2026, 16:00 UTC (17:00 Berlin), 45 min talk + 15 min Q&A, Zoom, live only.
Script: business-development/sales/funnels/agentic-testing-webinar/script.md
Offer rules: one sentence at the start, one block at minute 45, one reminder at the end.
-->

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

<!-- _class: light -->
<!-- header: 'Agentic Testing for Spring Boot · Agenda' -->

<div class="roof">
  <div class="top">🏠 Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><b>1</b>Trustworthy tests<small>Can I believe green?</small></div>
    <div class="pillar on"><b>2</b>Fast tests<small>Is one run cheap?</small></div>
    <div class="pillar on"><b>3</b>Short feedback<small>Do I learn it now?</small></div>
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
<!-- header: 'Agentic Testing for Spring Boot · Pillar 1' -->

<div class="roof">
  <div class="top">🏠 Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><b>1</b>Trustworthy tests<small>Can I believe green?</small></div>
    <div class="pillar"><b>2</b>Fast tests<small>Is one run cheap?</small></div>
    <div class="pillar"><b>3</b>Short feedback<small>Do I learn it now?</small></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

## Pillar 1

# Green is not enough

---

<div class="two">
  <div class="sketch bad">❌ <code>@SpringBootTest</code><small>for a utility class</small></div>
  <div class="sketch bad">❌ Mock of the class under test<small>you test the mock</small></div>
  <div class="sketch bad">❌ Assertions repeat the code<small>always green</small></div>
  <div class="sketch good">✅ One behavior, one clear assertion<small>fails when the behavior breaks</small></div>
</div>

<!--
Notes:
- Show real bad examples from the demo next to one meaningful test.
- TODO: pick the examples from the course demo folder.
-->

---

<!-- _class: light reveal -->

## Who tests the tests?

<div class="flow big">
  <div class="sketch accent">🧬 Mutation testing<small>break the code on purpose</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">🕵️ Reviewer agent<small>a second agent checks the tests</small></div>
</div>

* Surviving mutant = a test that proves nothing

<!--
Notes:
- Demo idea: agent test is green, PIT shows surviving mutants, agent fixes the test.
-->

---

<!-- _class: light -->
<!-- header: 'Agentic Testing for Spring Boot · Pillar 2' -->

<div class="roof">
  <div class="top">🏠 Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar"><b>1</b>Trustworthy tests<small>Can I believe green?</small></div>
    <div class="pillar on"><b>2</b>Fast tests<small>Is one run cheap?</small></div>
    <div class="pillar"><b>3</b>Short feedback<small>Do I learn it now?</small></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

## Pillar 2

# Make one run cheap

---

<div class="flow big">
  <div class="sketch">🔁 Agent runs tests<small>again</small></div>
  <div class="arrow">→</div>
  <div class="sketch">🔁 and again<small>and again</small></div>
  <div class="arrow">→</div>
  <div class="sketch bad">⏳ Slow build<small>x every loop</small></div>
</div>

<!--
Notes:
- Each slow build slows down each feedback loop of the agent.
-->

---

<!-- _class: light reveal -->

## Fast levers

<div class="flow big">
  <div class="sketch accent">🍰 Slices first<small>@WebMvcTest, @DataJpaTest</small></div>
  <div class="arrow">→</div>
  <div class="sketch accent">♻️ One context<small>per build</small></div>
</div>

* Many Spring contexts = context starvation

<!--
Notes:
- Show a real before and after time from the demo.
- Link: the-need-for-speed talk for the deep dive.
-->

---

<!-- _class: light metrics -->

## Before and after

- **TODO s** before
- **TODO s** after
- **TODO x** faster

<!--
Notes:
- Replace with real measurements from the demo project.
-->

---

<!-- _class: light -->
<!-- header: 'Agentic Testing for Spring Boot · Pillar 3' -->

<div class="roof">
  <div class="top">🏠 Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar"><b>1</b>Trustworthy tests<small>Can I believe green?</small></div>
    <div class="pillar"><b>2</b>Fast tests<small>Is one run cheap?</small></div>
    <div class="pillar on"><b>3</b>Short feedback<small>Do I learn it now?</small></div>
  </div>
  <div class="floor">your codebase</div>
</div>

---

<!-- _class: light section -->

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

<!-- _class: light section -->
<!-- header: 'Agentic Testing for Spring Boot · Together' -->

## Put it together

# My real setup

---

<div class="flow big">
  <div class="sketch accent">📄 CLAUDE.md / AGENTS.md<small>the rules</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">🧩 One skill<small>the glue</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">🪝 Hook<small>the feedback</small></div>
</div>

<!--
Notes:
- Works with Claude Code, Codex, Copilot and Cursor.
- Live demo or screen share of the real setup.
- Course reference for examples: agentic-testing-for-spring-boot-course (demo, spring-boot-testing-skills).
-->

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

<!-- _class: light -->
<!-- header: 'Agentic Testing for Spring Boot · Wrap-up' -->

<div class="roof">
  <div class="top">🏠 Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><b>1</b>Trustworthy tests<small>Can I believe green?</small></div>
    <div class="pillar on"><b>2</b>Fast tests<small>Is one run cheap?</small></div>
    <div class="pillar gone"><b>3</b>Short feedback<small>Do I learn it now?</small></div>
  </div>
  <div class="floor">your codebase</div>
</div>

<!--
Notes:
- A roof with one pillar removed.
- Ask: which pillar is the weakest in your project? Answer in the chat.
-->

---

<!-- _class: light statement -->
<!-- _header: '' -->

# The agent gives you speed. The **three pillars** keep the roof up.

---

<!-- _class: light -->

## Next step (optional)

<div class="flow big">
  <div class="sketch accent">🎓 Course<small>skills + full walkthrough</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">📞 1h call<small>about your project</small></div>
</div>

<!--
Notes:
- Calm block, 2-3 minutes. 30% off for 24 hours, say the end time in UTC and Berlin time.
- Say who it is not for. 60-day money-back guarantee. Say both prices after the discount.
- Put the link in the chat. If today was enough, that is fine too.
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
