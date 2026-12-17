<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-20: 2 scripts, style sheets and data requests on 57 pages failed to load

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A script or style sheet that does not load leaves part of the page unstyled or not working: a menu that does not open, a button that does nothing, a list that never fills. Visitors see it; nothing tells the site's owner.

**Likely fix:** Point each at a file that exists (a path changed in a release is the usual cause), or remove the reference.

**Where:**

- https://www.corgi.insure/: /docs/Corgi%20Privacy%20Policy.pdf (404), on 57 pages: /, /startup-insurance, /blog/startup-insurance-guide-for-founders and 54 more
- https://www.corgi.insure/: /docs/Corgi%20Terms%20of%20Service.pdf (404), on 57 pages: /, /startup-insurance, /blog/startup-insurance-guide-for-founders and 54 more

## Items expected open

- `SITE-20-0161378f` /docs/Corgi%20Terms%20of%20Service.pdf: answers 404 when a page asks for it (since 2026-12-17)
- `SITE-20-e2553060` /docs/Corgi%20Privacy%20Policy.pdf: answers 404 when a page asks for it (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
