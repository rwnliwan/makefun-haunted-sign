# Funniest Sign on a Haunted Server Room Door

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/rwnliwan/makefun-haunted-sign/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/rwnliwan/makefun-haunted-sign/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)

Entry for the make.fun bounty [Funniest Sign on a Haunted Server Room Door](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a): one funny line for the door of a haunted server room, at most 120 characters. An AI judge compares the lines two at a time and keeps the funnier one each round.

## The entry

> The ghosts have unionised. Hauntings now 9 to 5 only.

53 characters (limit: 120).

The joke: the ghosts have formed a union, so hauntings are now office-hours only — the supernatural reduced to shift work.

## How it works

`main.ts` (Node 22, standard library only) writes the entry line to
`process.env.ENTRY_OUTPUT` (default `/output/entry.txt`) with no trailing
newline.

```sh
node main.ts
```

See `trial-log.md` for the build log, kit verification, bundle and check results.
