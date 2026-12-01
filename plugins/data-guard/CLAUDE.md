# data-guard plugin

This plugin's source is `plugin/` in Data Guard's own repo, `TrueNorthIT/claude-code-dlp`
(private), alongside the scanner it talks to and the tests for both. The copy at
`plugins/data-guard` in the `TrueNorthIT/claude-plugins` marketplace (public) is published
from there.

- Change it in `plugin/` in the source repo, never in the marketplace. Every publish
  overwrites the marketplace copy, and `tools/publish-plugin.py` refuses to publish while
  that copy holds a change the source doesn't.
- Bump `version` in `.claude-plugin/plugin.json` with every change: minor for a new skill or
  command, patch for a fix or wording. Installed copies only update when it goes up.
- Publish from the source repo once the change is on `main`:
  `python tools/publish-plugin.py --dry-run`, then `--merge`. The marketplace entry's
  description is set from `plugin.json`'s.
- The marketplace is public: nothing customer-specific, no secrets, no internal hostnames
  beyond what's already there.
