# tacita

pay people privately, and still prove every token.

tacita is a tari ootle template and command line tool for bounty and ambassador payouts. each winner's amount stays hidden, and the contract enforces that the locked total goes to exactly the locked number of people, in one transaction. a sha-256 fingerprint of the winners list is locked on chain before payout, so anyone holding the list can check it wasn't changed afterwards.

**what it does not do (yet):** the contract can't see hidden amounts, so it does not check that each winner got the amount on the list, only the count and the total. checking the fingerprint today needs the whole list.

> named after tacita, the roman goddess of silence. the amounts are never said, the total is always proven.
>
> built for the tari november mvp build contest. status: template published on mainnet, and a first test round (one winner, 0.01 TARI, paid to my own address) was created and paid on mainnet on 30 nov 2026, followed by a demo round paying 4 winners (0.1 TARI in one transaction) to 4 accounts in my own wallet. no round with other people has been paid yet.

## on mainnet

| what | value |
|---|---|
| template (`Campaign`) | `template_7d80993c271e39f70577f4a9f63c667d415cc64cafba4465d3b96d6607a5bc46` |
| publish transaction | `ddae0f5144abfd1b31fc3e30668493bde513cfd0832bf60c15870d8e5170c69f` (accepted, 24 nov 2026, fee 2.891809 TARI) |
| test round campaign | `component_a4e6cb0b7db674b56a37ebd963b1ed11901892b31b4ad238028cbc7574560934` (1 winner, 0.01 TARI) |
| create transaction | `167db1b3645fdfb640efa3753f4ca067d9f4fec51e0c39e818e58bf7dfb17485` (accepted, 30 nov 2026, fee 0.003956 TARI) |
| pay transaction | `41a1c23a38a3347a0a01e7eb24db4e90884d55dfadb3f0159dadf08ffb8ae846` (accepted, 30 nov 2026, fee 0.01218 TARI) |
| demo round campaign | `component_ca69fa858edc3f0a6ba10cd090163b16ddf84e618ff290d0f851855d34ef0347` (4 winners, 0.1 TARI, all 4 are accounts in my own wallet) |
| demo manifest root | `d8a1751a3891b43d33000ee6f87b568e194f556ab7e71b485d200ccb9d5500ae` |
| demo create transaction | `61be2c451fabea0194d8f369be494c15ef510728799d21e2637d7999b1655c00` (accepted, 30 nov 2026, fee 0.003963 TARI) |
| demo pay transaction | `0a73a15e8d54d3fcf0532072abd21f574528524bcd5a2e4275a32b599ee3f683` (accepted, 30 nov 2026, fee 0.032175 TARI, 4 hidden outputs) |

the demo round's winners file is public: [`examples/demo-round.csv`](examples/demo-round.csv). paste it into the checker on the [page](https://hackid02.github.io/tacita/#check) (or press "try a sample"), or run `tacita check --winners examples/demo-round.csv`, and you get the fingerprint the campaign locked: `d8a1751a3891b43d33000ee6f87b568e194f556ab7e71b485d200ccb9d5500ae`.

## the rules `pay` enforces

1. only the campaign owner can pay (checked through the transaction signer)
2. a round can only be paid once
3. exactly one hidden output per winner (max 16 per round, ootle's stealth output limit)
4. no output carries a viewable balance proof
5. no output promises a minimum value
6. nothing is paid out in the clear
7. the amount taken from the vault equals the announced round total

## use

tacita talks to your own ootle wallet (walletd). the wallet signs and pays the fee; tacita never sees your keys.

1. in the wallet, open **API Keys** and create a key. in a terminal: `set TACITA_API_KEY=tw_...` (windows) or `export TACITA_API_KEY=tw_...`
2. `tacita doctor` checks the connection.
3. write a winners file, one `address,amount` per line (amounts in TARI, at most 16 lines):
   ```
   # round 1
   otl_1abc...,1.5
   otl_1def...,0.75
   ```
4. `tacita check --winners winners.csv` prints the total, headcount and manifest root.
5. `tacita create --template <template address> --name "round 1" --winners winners.csv` locks the total in a new campaign.
6. `tacita pay --campaign <component address> --winners winners.csv` pays everyone in one transaction, amounts hidden.
7. `tacita close --campaign <component address>` returns anything left.

add `--dry-run` to any command to see the transaction without sending it.

## build

```
rustup target add wasm32-unknown-unknown
cd template
cargo build --target wasm32-unknown-unknown --release
```

## license

mit
