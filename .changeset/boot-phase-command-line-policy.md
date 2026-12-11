---
"pnpm": patch
---

When pnpm installs config dependencies and the pnpm version from `packageManager`, a setting given on the command line now outranks the same setting in `bootConfig`. For example, `--config.minimum-release-age=10080` applies there even if `bootConfig` sets `minimumReleaseAge: 0`. pnpm used the `bootConfig` value before.
