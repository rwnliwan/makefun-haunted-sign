# Trial log — makefun-haunted-sign (builder #5, batch 9prog)

- Bounty: Funniest Sign on a Haunted Server Room Door
- Slug: `u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a`
- Bounty page: https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a
- Deadline: 26 Nov 2026 23:15 WITA (2026-11-26T15:15:00Z)
- Prize: $2, winner-take-all (1st place only)
- Field at research time: 222 submissions (detail endpoint, ~16:00 WITA 26 Nov 2026)
- Entry limit: 120 characters (gate: UTF-8 text, 1–120 characters, not only whitespace)
- Harness: program/v1; judge: z-ai/glm-5.3-flash pairwise, margin 1–5, 3 blind rounds

## Entry text (chosen by coordinator research, built exactly as given)

> The ghosts have unionised. Hauntings now 9 to 5 only.

- Length: 53 characters (Python `len()`), within the 120-character limit.
- Mechanism (from coordinator research): the ghosts have unionised, so
  hauntings run on office hours only — the supernatural as shift work.
  Verified 0-hit in the field for "union" and "9 to 5"; avoids the saturated
  angles (ghost on call, feed the ghost, tickets, rack, root, reboot,
  midnight, stairs).

## Kit verification (fresh download, 26 Nov 2026)

- Kit URL: https://make.fun/c/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/kit
- Downloaded `kit.tar.gz`: 15,991,306 bytes,
  sha256 `15577fed8475b4a0af8cce7a624b21c2d32ed67e5466565753352dd52b7ee244`
- Extracted to `kit-extract/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a-kit/`
- CLI: `kit-extract/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a-kit/cli/makefun.mjs`
- `kit.json` bundle_sha256: `2231d2301b183407b06a0320bf78f4828269ce6aff8425e9301f60c97a8f3457`
- Expected (comp-5.json bundleSha256): `2231d2301b183407b06a0320bf78f4828269ce6aff8425e9301f60c97a8f3457`
- Match: YES — no re-download needed.

## Build steps

1. Wrote `main.ts` by hand in this session (Node 22, standard library only):
   `const ENTRY = "The ghosts have unionised. Hauntings now 9 to 5 only."`,
   writes it to `process.env.ENTRY_OUTPUT ?? "/output/entry.txt"` with no
   trailing newline, creating the parent directory first.
2. Wrote `README.md` with the three live make.fun badges (bounty, rank,
   reward), the entry text quoted with its 53-character count, and a link to
   the bounty page.
3. Wrote `LICENSE` (MIT, Copyright (c) 2026 rwnliwan, SPDX-License-Identifier: MIT).
4. Wrote `.makefun/owner.json` with wallet
   `FwUebjzYUBF6uybmEkUkiQf9z35bGGQuUE3GrToXFcUq`.
5. Grepped the whole repo for the forbidden badge-provider word before
   committing: 0 matches.
6. Local test: ran `node main.ts` with `ENTRY_OUTPUT` pointed at a temp file,
   then checked the output bytes.

## Local test result

- Output file: exactly 53 bytes, byte-identical to the entry text above.
- Trailing newline: none.
- `node --check`-equivalent: `main.ts` runs clean on Node v24.22.1 with no
  dependencies (standard library only).

## Bundle and check results

(To be filled in with the real numbers after the bundle and check runs.)
