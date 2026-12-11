# Back Issues: Winter Veil

A quarterly volume of magazines for
[Back Issues](https://github.com/drveoj/backissues). This repository is the
addon folder itself: it deploys to `Interface\AddOns\BackIssues_2026_Q4`.

Everything but this README, the release settings and the .toc is written by
BackIssues-Press: `python tools/press.py piles/2026-q4.json`. The volume gains
a month's pile at a time; each release is that month's issues added.

## Releasing

With [addon-release](https://github.com/drveoj/addon-release):

    addon-release bump --minor "New: ..."
    addon-release release --publish
