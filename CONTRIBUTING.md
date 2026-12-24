# Adding a skill

Keep one source directory per skill. The directory travels with the user when they install that skill alone.

```text
skills/<name>/
  SKILL.md
  references/  # optional, loaded for specific tasks
  schemas/     # optional, machine-readable formats
  examples/    # optional, small working examples
```

1. Give the folder and the `name` in the YAML frontmatter the same lowercase, hyphenated identifier. Write a description that lets an agent recognize when the skill applies.
2. Keep the entry point short. Link supporting files with relative paths inside the skill. Avoid dependencies on a repository checkout, sibling skills, personal paths, or a particular agent unless the skill explicitly needs them.
3. Add a row to both README tables. Describe the outcome and disclose any required tools. A new folder under `skills/` is discovered automatically.
4. From the repository root, inspect the catalog and validate the plugin with available clients.

```sh
npx skills add . --list
claude plugin validate . --strict
agy plugin validate . --strict
```

For a portability check, enter an empty test project and run `npx skills add /path/to/hstack --skill <name>` with the actual path and name. Check that the installed skill resolves every reference, then try a representative task and a missing-prerequisite case. Schema validation alone cannot establish UI behavior.

## Packaging

The root `plugin.json` carries portable plugin metadata. Keep the identity and version aligned in `.claude-plugin/plugin.json` and `.cursor-plugin/plugin.json`. Local discovery links and generated archives stay out of source control.

From a committed revision, create an installable plugin archive and a standalone skill archive with Git.

```sh
mkdir -p dist
git archive --format=zip -o dist/hstack.zip HEAD plugin.json .claude-plugin .cursor-plugin skills
git archive --format=zip -o dist/vis-e2e.zip HEAD:skills vis-e2e
```
