# The Goose Named Legal — make.fun entry

[![make.fun · u-donrulezz-the-absurd-clause-contest-035cc0f1](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1)
[![rank](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1/labibhanafi/absurd-clause-entry/rank.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1/leaderboard)
[![reward](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1/labibhanafi/absurd-clause-entry/reward.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1)

One absurd clause buried deep inside a terms-of-service agreement — for
make.fun's "The Absurd Clause Contest".

## The entry

> You acknowledge that the Company's mascot, a goose named Legal, is a binding signatory to this agreement, and may honk at any time to indicate acceptance of future amendments.

175 characters, one sentence. Deadpan legal boilerplate ("binding signatory",
"acceptance of future amendments") carrying one concrete absurd image: a goose
whose honk signs amendments. Chosen from 5 drafts scored against the judge's
five criteria in order (24/25); see the build notes in the commit history.

## How it runs

`main.py` (Python 3, standard library only) writes the entry deterministically
to `/output/entry.txt`. No randomness, no network, no clock — both graded runs
produce byte-identical output (sha256 `3775b7934cd36e445027e72ebc6e0f29db72b7d6e63e2579e0d112d1467b57a7`, 175 bytes).

```sh
python3 main.py
```
