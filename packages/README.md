# Local package catalog

These builds were tested on one CachyOS system. This catalog does not distribute packages.

| Build | Purpose | Release considerations |
| --- | --- | --- |
| fingerprintctl 0.6.0-2 | Audit PAM changes, verify backups and preview retention | Requires an existing baseline. Remove host-specific snapshot IDs and review migration before distribution. |
| Noctalia Greeter 1.7.3-1.2 | Backport [upstream PR 183](https://github.com/noctalia-dev/noctalia-greeter/pull/183) for automatic fingerprint scanning and interactive password fallback | Check for upstream support before rebuilding. Preserve the matching stock package and configuration together. |

On the reference desktop, both fingerprint login and password fallback after timeout passed. Test each path independently after updates. Keep a separate authenticated recovery session available when changing login settings.
