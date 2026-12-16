---
marp: true
theme: pragmatech
title: 'Agentic Testing for Spring Boot'
class: light
paginate: true
transition: pt-fade
header: 'Agentic Testing for Spring Boot · Live Webinar'
footer: '![](../../shared/assets/logo.webp) Philip Riecks · [@rieckpil](https://x.com/rieckpil) · [PragmaTech GmbH](https://pragmatech.digital/)'
---

<!-- Webinar: 16:00 UTC, 45 min talk + 15 min Q&A, Zoom, live only. Menti: add code here -->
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

Live Webinar · December 17, 2026

<!--
Notes:
- Welcome.
-->

---

## Participate During the Talk

![bg right:36% h:420](../../shared/assets/agentic-testing-spring-boot/mentimeter-qr.png)

Go to [menti.com](https://www.menti.com/) and enter the code **0000 0000**.

<!--
Notes:
- Replace the QR image (shared/assets/agentic-testing-spring-boot/mentimeter-qr.png) and the code.
-->

---

![bg right:33% fit](../../shared/assets/location.png)

### About Philip

- Software Engineer from Herzogenaurach (HQ of adidas & Puma), Germany 🍻
- Blogging and content creation about testing Java and Spring Boot applications 🍃
- Founder of [PragmaTech GmbH](https://pragmatech.digital/) - **Enabling Developers to Frequently Deliver** Software with **More Confidence**

---

<!-- _class: light agenda -->

## Agenda

1. My agentic dev setup
2. Fast feedback loops
3. Green is not enough
4. Guardrails and quick wins

<!--
Notes:
- Structure follows the 3 reasons on the landing page, plus a wrap-up.
-->

---

<!-- _class: light section -->
<!-- header: 'Agentic Testing for Spring Boot · My setup' -->

## 01 - My agentic dev setup

# How I build Spring Boot with agents

---

## Early ideas: the setup

- Claude Code as daily driver (ideas also work for Codex, Copilot, Cursor)
- `CLAUDE.md` / `AGENTS.md`: build commands, test commands, conventions
- Skills for recurring tasks (write a slice test, add a Testcontainers IT)
- Hooks: run formatter and fast tests after each edit
- Live demo idea: agent adds a feature to a small Spring Boot app

<!--
Notes:
- Show the real setup, no slides-only theory.
- TODO: pick the demo app (Book API from the-need-for-speed?).
-->

---

<!-- _class: light statement -->

# The agent is only **as good as its feedback loop**

---

<!-- _class: light section -->
<!-- header: 'Agentic Testing for Spring Boot · Speed' -->

## 02 - Fast feedback loops

# A fast test suite is now non-negotiable

---

<!-- _class: light metrics -->

## Why speed matters more with agents

- **10x** more test runs per feature than a human
- **N x slow build** = slow every loop iteration
- **Tokens + time** burned while the agent waits

<!--
Notes:
- Replace placeholder numbers with real measurements from the demo.
-->

---

## Early ideas: speed levers

- Test slices (`@WebMvcTest`, `@DataJpaTest`) over `@SpringBootTest`
- Spring TestContext caching: avoid `@MockitoBean` and `@DirtiesContext` explosions
- Reuse Testcontainers (singleton pattern, `@ServiceConnection`)
- Run only affected tests first, full suite later
- Tell the agent in `CLAUDE.md` which command is the fast one

<!--
Notes:
- Link to the-need-for-speed talk for the deep dive.
-->

---

<!-- _class: light section -->
<!-- header: 'Agentic Testing for Spring Boot · Quality' -->

## 03 - Green is not enough

# Tests that only mirror the code

---

<!-- _class: light quote -->

> The agent wrote the code and the tests. Both can be wrong in the same way.

Idea for the opening of this section

---

## Early ideas: what a comprehensive suite looks like

- Agent tests often repeat the implementation (mock everything, assert the mock)
- Check: does the test fail when the behavior breaks?
- Mutation testing (PIT) as an objective check on agent tests
- Right test at the right level: unit, slice, integration
- Review checklist for agent-written tests

<!--
Notes:
- Demo idea: agent-written test is green, PIT shows surviving mutants, agent fixes it.
-->

---

<!-- _class: light section -->
<!-- header: 'Agentic Testing for Spring Boot · Guardrails' -->

## 04 - Guardrails and quick wins

# Ship with confidence

---

## Early ideas: guardrails

- Architecture tests (ArchUnit) as rules the agent cannot ignore
- Coverage and mutation thresholds in the build
- Separate agent roles: one writes code, another reviews tests
- Human review stays: focus on test intent, not syntax

---

## Takeaways

1. Show the agent how to run fast tests
2. Keep the suite fast, the agent runs it all day
3. Do not trust green: verify test quality
4. Add guardrails to the build, not only to the prompt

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
