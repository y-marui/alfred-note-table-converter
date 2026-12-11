---
description: "This project's Alfred Configuration Builder settings: currently none (no userconfigurationconfig entries in workflow/info.plist), the rule for adding settings, and links to the generic Configuration Builder reference."
read_when: "Adding a user-configurable setting to the workflow, or checking which Configuration Builder variables exist."
---
# Configuration Builder

This workflow currently defines **no** Configuration Builder variables:
`workflow/info.plist` has no `userconfigurationconfig` entries, and the Go binary reads no
environment variables set through Alfred Preferences.

## Adding a setting

User-configurable values go in Configuration Builder (`userconfigurationconfig` in
`workflow/info.plist`), not in the Alfred `variables` key (see `AI_CONTEXT.md`, Configuration Management).

- Variable names use lowercase with underscores (for example `max_rows`).
- Alfred passes each `variable` to the script as an environment variable, so the Go side reads it
  with `os.Getenv("variable_name")`.
- Checkbox values are `"1"` (checked) or `""` (unchecked), not `"true"`/`"false"`.
- Update the table below in the same change.

## Reference

The widget types (`textfield`, `textarea`, `checkbox`, `popupbutton`, `filepicker`, `slider`),
their XML examples, and their config keys are in the shared notes:

- [alfred-workflow-notes/configuration-builder.md](alfred-workflow-notes/configuration-builder.md): entry structure, how variables reach scripts, `textfield` / `textarea` / `checkbox`
- [alfred-workflow-notes/configuration-builder-selection-widgets.md](alfred-workflow-notes/configuration-builder-selection-widgets.md): `popupbutton` / `filepicker` / `slider`

Those examples use Python for the script side; in this project the equivalent is `os.Getenv` in Go.

## This project's configuration

| Variable | Type | Default | Description |
|---|---|---|---|
| (none) | | | |
