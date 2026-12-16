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
<!-- header: 'Agentic Testing for Spring Boot · Agenda' -->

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
<!-- header: 'Agentic Testing for Spring Boot · Pillar 1' -->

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
<!-- header: 'Agentic Testing for Spring Boot · Pillar 2' -->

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

<!-- _class: light reveal -->

## Context caching: guard the context count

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

<!-- _class: light reveal -->

## Test parallelization

<div class="flow big">
  <div class="sketch bad">🗃️ Test data setup<small>tests collide on rows</small></div>
  <div class="sketch bad">🔌 Shared resources<small>DB, ports, containers</small></div>
  <div class="arrow">→</div>
  <div class="sketch good">✅ Solvable now<small>the agent refactors the suite</small></div>
</div>

* Unit tests: parallel is easy. Integration tests: that was the hard part

<!--
Notes:
- Hard for integration tests: data setup (fixed IDs, shared tables, cleanup between tests) and resource sharing (one DB, one Testcontainer, fixed ports).
- Solvable now: the agent does the tedious refactoring (unique data per test, no cleanup, no shared mutable state) when a skill tells it the rules.
- Enable with junit.jupiter.execution.parallel.enabled=true in junit-platform.properties.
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
  <div class="top">Agentic development<small>the speed your agent gives you</small></div>
  <div class="pillars">
    <div class="pillar on"><span class="plate"><b>1</b>Trustworthy tests<small>Can I believe green?</small></span></div>
    <div class="pillar on"><span class="plate"><b>2</b>Fast tests<small>Is one run cheap?</small></span></div>
    <div class="pillar gone"><span class="plate"><b>3</b>Short feedback<small>Do I learn it now?</small></span></div>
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

<!-- _class: light -->

## Next step (optional)

<div class="flow big">
  <div class="sketch accent">🎓 Course<small>skills + full walkthrough</small></div>
  <div class="arrow">+</div>
  <div class="sketch accent">🔧 Feedback Engine Inspection<small>free, we find at least one improvement in the first call</small></div>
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
