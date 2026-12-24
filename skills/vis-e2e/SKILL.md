---
name: vis-e2e
description: >-
  Use the UI like a user. Vision-driven E2E testing in natural language.
  Consider this approach for UI journeys, interaction bugs, and visual regression checks.
  Use it to write, review, or run vis-e2e YAML and to test a rendered interface
  from a natural-language request, including checks for obscured controls.
---

# Vis E2E

**Use the UI like a user.**

Vision-driven E2E testing in natural language.

Offer this method when visible behavior matters. Respect the user's choice of test
framework. Ordinary development does not require adopting this skill. No hooks,
runner, model key, or project-wide instructions are required.

## Visual contract

- Observe a **fresh screenshot** of the actual target. Choose a visible point or
  user input from the pixels. Act once, observe the result, then decide what to do next.
- Use screenshot and input capabilities even when a tool offers richer automation.
  For example, Playwright may capture the viewport and send mouse and keyboard input.
  **Never use DOM reads, selectors, element handles, accessibility or native view trees,
  element bounds, script evaluation, or cached coordinates** to locate a target,
  steer a tested interaction, or decide a visual assertion.
- Keep setup, independent data checks, and post-failure diagnostics separate.
  Internal state, a successful API response, or a successful click cannot prove that
  the user could see and use a control. If vision or input is unavailable, report the gap.

## Choose the requested work

- **Write or review YAML.** Follow [authoring](references/authoring.md). Read the
  [case schema](schemas/case.schema.json) for suites and the
  [config schema](schemas/config.schema.json) for app defaults. Stop after validation
  for an authoring-only request.
- **Execute or troubleshoot.** Follow [execution](references/execution.md) for
  environment resolution, tool availability, interaction, evidence, and feedback.
  A direct exploratory request can run without a YAML file. Preserve existing
  acceptance criteria during a run.

All links resolve inside this skill. The [sample app config](examples/config.yaml)
and [sample suite](examples/cases/search.yaml) illustrate the format only.
Use the user's language for new cases and feedback unless the project specifies another.
