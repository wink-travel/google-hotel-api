---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
Google's published Hotel APIs schema files and dev guide.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Java 21, Maven; JAXB objects generated with jaxb-maven-plugin from the Google Hotel APIs schema files.

**Verify with:**
- `mvn clean compile` and `mvn clean test`

**Constraints for this repository:**
- Generated from the XSD schemas: fix schema handling in the Maven plugin configuration, not in generated classes.
- Modules: hint, hotel-list, landing-pages, query, transaction. Name the one concerned.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
