# Rego in JavaScript desk round entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p683/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p683/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

This repository is the entry for the [Rego in JavaScript desk round of
Friday 18 December 2026](https://make.fun/bounty/desk-spec-rego-20261218) on make.fun.

The entry is one file, `DESK.json`, naming the campaign it joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

It carries no work of its own. The campaign rebuilds Rego, the policy
language of the Open Policy Agent, in plain JavaScript with no
dependencies, to a design the house published: `DESIGN.md` and
`design/dag.json` split the work into leaves, each with its weight, its
parent leaves and its own files. A leaf is built on the campaign's desk
and checked there on hidden cases against the outcomes the house
computed from OPA v1.23.0's official image, with no case already
passing allowed to break and a code quality gate over the files. The
first valid build of each leaf takes its weight in points, and the
accounts with the most points from leaves credited inside the round's
168-hour window share the prize.

Beside `DESK.json` this tree holds only this README, an MIT `LICENSE`,
and make.fun's own `.makefun/owner.json` claim file, as the desk_entry
rule requires. The work itself goes to the desk, never to this entry.
