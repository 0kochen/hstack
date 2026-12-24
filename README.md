# hstack

[简体中文](README.zh-CN.md)

A collection of independent [Agent Skills](https://agentskills.io/) for software development. Install the skills you need, or load the collection as a plugin.

## Skills

| Skill | Use it for |
| --- | --- |
| [vis-e2e](skills/vis-e2e/SKILL.md) | Write and run natural-language UI tests. The agent looks at live screenshots, interacts through user inputs, and checks what appeared on screen. |

## Install

Run this from the project where you want to use the skill.

```sh
npx skills add 0kochen/hstack --skill vis-e2e
```

Choose your agent and installation scope when prompted. To see the available skills before installing, run `npx skills add 0kochen/hstack --list`.

**Manual install.** Copy the entire [vis-e2e directory](skills/vis-e2e) into your agent's skills folder. Keep the schemas, references, and examples alongside `SKILL.md`.

**Plugin install.** Antigravity can load the collection with `agy plugin install https://github.com/0kochen/hstack`. To try the plugin in Claude Code from a local checkout, run `claude --plugin-dir /path/to/hstack`. Plugin commands may include the `hstack:` namespace.

## Try vis-e2e

**Use the UI like a user.** Vision-driven E2E testing in natural language.

> Use vis-e2e to check the filter panel on the mobile storefront. Before applying a filter, check that the bottom navigation leaves the entire Apply button visible. Capture the result.

For repeatable checks, keep the same journey as YAML.

```yaml
environment: Open the test storefront in Chrome. Prefer Playwright for screenshots and input.
cases:
  - name: Apply the stock filter
    steps:
      - act: Open Filters and select In stock. Leave the panel open.
      - assert: The entire Apply button is visible above the bottom navigation.
      - act: Click Apply once.
      - assert: The panel closes and the In stock filter chip is visible.
```

The agent locates controls from the rendered screen. A partially covered button can fail the visual check even when a click would succeed. Running the test requires an agent that can inspect screenshots and a tool that can send user inputs. If the required environment is unavailable, the agent reports what blocked the run.

See the [app defaults](skills/vis-e2e/examples/config.yaml), [search and filtering cases](skills/vis-e2e/examples/cases/search.yaml), [writing guide](skills/vis-e2e/references/authoring.md), and [execution guide](skills/vis-e2e/references/execution.md).

## Extend hstack

Each directory under `skills/` is independently installable. See [Adding a skill](CONTRIBUTING.md) for the layout and local checks.

The collection layout and selective installation approach were inspired by [pstack](https://github.com/backnotprop/pstack).
