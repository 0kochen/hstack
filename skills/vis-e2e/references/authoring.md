# Author visual E2E cases

## Where the specification belongs

Use the application's existing test layout. For a new layout, put optional app
defaults in `<app>/e2e/config.yaml` and group related journeys in
`<app>/e2e/cases/<feature>.yaml`. Keep different apps' defaults separate.
The [sample config](../examples/config.yaml) and [product search suite](../examples/cases/search.yaml)
illustrate two journeys through a test catalog. Replace their targets, fixture names, and sample data with
ones that actually exist. Adjust editor schema links relative to the destination
or omit those comments.

Read the applicable JSON Schema before writing. Its descriptions and examples
define the supported fields, types, and scope.

- [App configuration](../schemas/config.schema.json)
- [Feature suite](../schemas/case.schema.json)

## Design for an observable failure

1. Identify the behavior a user can confirm on screen. Reuse the matching case
   if it already detects the regression. Add a distinct case when the starting
   condition or expected outcome differs. Give each case a unique name in its file.
2. Establish a reproducible starting state. Use real project fixtures only for
   prerequisites or independent checks. A session fixture is fine for testing
   profile editing. A login test must traverse the login UI. Each case must
   work alone, including when run before its siblings.
3. Describe a user goal with visible labels and concrete test data. Leave
   coordinates, gestures, and transient layout decisions to the executing agent
   unless the gesture itself is under test. Reference test identities without secrets.
4. Split the action at each state that must be witnessed. For a covered button,
   check the button **before** tapping it. For a confirmation dialog, observe the
   dialog before dismissing it and check what happened to the underlying content.
5. Write an assertion that a reviewer could judge from the captured screen.
   State the exact visible result. Split unrelated conditions when separate
   evidence would be helpful. Ask for a separate data check only for facts
   a screenshot cannot establish, such as the number of persisted records.

A correct result count alone would miss a partly hidden filter button.

```yaml
cases:
  - name: Apply a stock filter on a small screen
    steps:
      - act: Open Filters and select In stock. Leave the panel open.
      - assert: The entire Apply button is visible above the bottom navigation.
      - act: Tap Apply once.
      - assert: The panel closes and the In stock filter chip is visible.
```

## Check the result

Parse YAML with duplicate-key detection and validate against the applicable
Draft 2020-12 schema when a validator is available. Also check name uniqueness
within each file, the effective environment for each case, and fixture availability.
Quote strings that YAML might parse as another type or mapping. Use a block
scalar for multiline instructions. Never paste credentials or real personal data.

Report files and cases changed, checks actually performed, and unresolved
requirements. If validation was manual, label it as such. A valid specification
provides no evidence that the UI has passed.
