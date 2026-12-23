---
'@unergy-dev/gandalf': patch
---

Fix fields staying white in dark mode. The `bni/*` and `base/*` tokens had no dark values, so
`GInput`, `GSearchField`, `GKitSelect` and every other field kept a white fill, and `base/foreground`
text stayed dark on a dark surface. Light mode does not change.
