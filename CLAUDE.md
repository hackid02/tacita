# tacita: handoff notes for claude code

read this first. it is the state of the project as of 30 nov 2026, written at the end of the
claude.ai session that built it.

## deadline

tari ootle november build contest (theme: MVP, "something you could go to market with today").
**submission cutoff: 00:00 UTC 1 dec 2026 = 01:00 on 1 dec in lagos (the user's time zone).**
time is the constraint now. a submitted entry beats a perfect unsubmitted one.

- contest thread: https://community.tari.com/t/november-build-contest-thread-mvp/520
- full rules: https://community.tari.com/t/ootle-launch-date-and-launch-contest-rules/323/1
- judged by the tari council on theme fit, innovation and code quality (subjective).

### required to be eligible (missing any = disqualified)
1. post in the contest thread (one post per entry) with:
   - public link to code and/or app (repo + github pages site)
   - description of the project
   - a tari payment address for winnings (the user's **minotari L1** address from the console wallet, not the ootle one)
   - link to a public social post announcing the entry, on **bluesky, reddit, medium or youtube** (this month's rule)
2. code under an OSI license (MIT: done). code new since 1 nov (repo started 23 nov: done). coding agents are allowed.
3. if the entry is updated after posting, edit the post and add a "changes" section.

## what tacita is

private bounty/ambassador payouts on tari ootle. one transaction pays every winner with a hidden
(stealth) output. the contract enforces the headcount and the total, and stores a sha-256
fingerprint of the winners list so anyone holding the list can check it wasn't changed.

honest limits (keep these in the README and the post, do not overclaim):
- the contract cannot see hidden amounts, so it enforces count and total, not each winner's share.
- checking the fingerprint today needs the whole list.
- in a very small round, shares are easier to guess from the total.

## repo layout

- `template/`: the ootle template (rust to wasm). `src/lib.rs` is the `Campaign` component:
  `new(name, total, headcount, manifest_root: Hash32, funding: Bucket)`, `pay(statement)`, `close() -> Bucket`, `summary()`.
  `tests/campaign.rs`: 20 engine tests (run in CI only, they need the wasm32 target).
- `cli/`: `tacita` command line tool. talks to the user's local ootle wallet (walletd) over json-rpc.
  commands: `doctor`, `check`, `fund`, `create`, `pay`, `close`. `--dry-run` prints instead of sending.
  8 unit tests, including tests that parse every request with walletd's own request types.
- `docs/`: github pages site (one html file + fonts + brand). live at https://hackid02.github.io/tacita
  the browser fingerprint logic in `docs/index.html` must match `cli/src/manifest.rs` byte for byte.
- `DESIGN.md`: design rules for the page. **do not redesign the page again**; it is good enough.
- `.github/workflows/ci.yml`: builds the wasm (opt-level z + wasm-opt), runs tests, builds `tacita.exe` on windows.
  last fully green run: #14 (commit 8496b9a).

## on mainnet (done)

| what | value |
|---|---|
| template `Campaign` | `template_7d80993c271e39f70577f4a9f63c667d415cc64cafba4465d3b96d6607a5bc46` |
| publish tx | `ddae0f5144abfd1b31fc3e30668493bde513cfd0832bf60c15870d8e5170c69f` (accepted, fee 2.891809 TARI) |
| user's account component | `component_5286446acff808c0fcad494ce7b74e19238b446b02394242328d974261d3fe36` |
| user's account public key | `38f5e4091bb27a33dc3babd220fe1620a2d04cd8fc6145b49de711501013330f` |

balance after publishing: roughly 2 TARI total, split between revealed and confidential. run
`tacita doctor` to see the current split before spending anything.

## the user's setup (windows)

- tari ootle wallet: `tari_ootle_walletd.exe` (v0.55.0) running in its own cmd window. web ui at http://localhost:5100.
  json-rpc at `http://127.0.0.1:5100/json_rpc` (the cli default; confirmed working with `tacita doctor`).
  **never press ctrl+c in the walletd window: it shuts walletd down.**
- tacita.exe: downloaded from the CI artifact `tacita-windows` (no local rust toolchain needed).
- git: repo at `C:\Users\Hackid\Downloads\tacita`, pushes to https://github.com/hackid02/tacita as hackid02.
- api key: set per terminal with `set TACITA_API_KEY=...` (cmd) or `$env:TACITA_API_KEY="..."` (powershell).
  **never print, log, commit or echo the api key, wallet password or seed words.** the first read-only key
  was exposed in a screenshot and should be revoked.

## how funds work on ootle (learned the hard way)

- claimed burns arrive as **confidential** (stealth) TARI. fees and campaign funding are paid from the
  account's **revealed** balance. a transaction whose max fee exceeds the revealed balance is rejected
  before running (no fee charged).
- `tacita fund --amount X` moves X from confidential to revealed (stealth transfer to your own address,
  spending only confidential funds). it needs an api key that may submit transactions.
- the vault ui "send revealed funds" checkbox is easy to get backwards; prefer `tacita fund`.
- default `--max-fee` is 50000 µT (0.05 TARI). revealed balance must cover round total + max fee.

## what is NOT done yet (in priority order)

1. **micro round on mainnet** (1 winner = the user's own address, ~0.01 TARI). this is the first real
   end-to-end use and also checks the one remaining risk: the contract stores the transaction signer as
   owner at `create`; if walletd signs later transactions with a different key, `pay`/`close` would fail
   and funds would stay locked. keep the amount tiny.
   ```
   tacita doctor
   tacita fund --amount 0.1
   # winners file micro.csv with one line: <user's otl_ address>,0.01
   tacita check --winners micro.csv
   tacita create --template template_7d80993c271e39f70577f4a9f63c667d415cc64cafba4465d3b96d6607a5bc46 --name "micro test" --winners micro.csv
   tacita pay --campaign <component printed by create> --winners micro.csv
   ```
   record the transaction ids and campaign address in the README "on mainnet" table.
2. if the micro round works: a real round with 3 to 5 real people, if the user can collect their ootle
   addresses in time. otherwise the micro round is the proof; say so plainly.
3. submission: contest thread post + social post (bluesky/reddit/medium/youtube) + L1 payment address.
   the user writes the post; keep it plain, lowercase, no em dashes, no hype.
4. only if time is left: a short screen recording of create/pay, and the page reading a real campaign.

## things to avoid

- no more page redesigns, logo work or design research.
- no new features (merkle receipts, live lookup, mcp, simulations) before the submission is posted.
- do not change `template/src/lib.rs`: it is published; changing it means republishing for ~2.9 TARI the user doesn't have.
- do not claim anything on the page, README or post that hasn't happened on mainnet.

## user's writing preferences

lowercase by default, plain human tone, no em dashes, no buzzwords ("game changer", "seamless", "leverage"...),
no marketing voice. the user is not a developer: explain steps simply, one at a time.
