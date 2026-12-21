# The badges on the landing page load from img.shields.io

Found by `node gate-kit.js links` on 2026-12-21. Recorded rather than fixed, because part of the
fix is a decision only the owner can make.

`docs/index.html` loads 5 images off-origin:

| `https://img.shields.io/github/stars/drsamonline/neon-runner?style=for-the-badge&amp;labelColor=0b0014&amp;color=ff2d95` |
| `https://img.shields.io/github/forks/drsamonline/neon-runner?style=for-the-badge&amp;labelColor=0b0014&amp;color=00e5ff` |
| `https://img.shields.io/github/last-commit/drsamonline/neon-runner?style=for-the-badge&amp;labelColor=0b0014&amp;color=ff2d95` |
| `https://img.shields.io/github/license/drsamonline/neon-runner?style=for-the-badge&amp;labelColor=0b0014&amp;color=00e5ff` |
| `https://img.shields.io/badge/version-3.0.1-ff2d95?style=for-the-badge&amp;labelColor=0b0014` |

**Why this is a finding.** A page that describes itself by asking an image service makes a network
request on its first screen. A badge that fails to load leaves a gap rather than an error, so the
failure is silent.

**Why it is not fixed here.** `drsamonline/badge-kit` draws badges locally, and the claims this
repository owns (licence, version, tests, offline) can be replaced outright. The counts it does not
own - stars, last commit, issues, a release that has not happened - cannot: a local badge for those
freezes a number on the day it was drawn, which is the false claim badge-kit exists to prevent.

The decision:

1. **Drop the counters this repository does not own.** The page then states nothing it cannot check.
2. **Keep them, off the page.** A README badge is not fetched until someone reads the README.
3. **Keep them and accept the exception**, declared in `GATE.json`'s `ignore` list, so the check
   records the decision instead of failing on it.

Until one is chosen, `links` stays red on this repository. **A blocked red beats a false green.**
