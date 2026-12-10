---
'@unergy-dev/gandalf': minor
---

Add `disabled` to `GCardToggle`. A disabled card renders a native `disabled` button with
`data-disabled`, at half opacity with `cursor-not-allowed` and no hover or press overlay, and never
emits `update:modelValue`, like `GCardCheck` and `GCardToggleBox`.
