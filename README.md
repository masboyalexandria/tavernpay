# TavernPay — recurring payment mandates on Gno.land

**Lock escrow once; get paid on schedule, forever — no one has to remember, and no one can take the money early.** A payer locks `amount × maxPayments` ugnot in the TavernPay realm and names a payee. Once a payment falls due (by block height), anyone — a keeper — can execute it, and the realm pays the payee from escrow. The payer can cancel at any time and reclaim the remaining escrow.

**Demo video:** https://www.youtube.com/watch?v=6qGW1mdgDoI
**DoraHacks submission:** https://dorahacks.io/build/52122
**Live realm dashboard (gnoweb — see the mandates that already paid out):** https://onyx.testnets.gno.land/r/g1h2fd0ykqkfgh6heggn6uh0r9qnxz9ujpka5fce/tavernpay
**Realm path:** `gno.land/r/g1h2fd0ykqkfgh6heggn6uh0r9qnxz9ujpka5fce/tavernpay`

Built for the **Gnome Tavern Hackathon** (DoraHacks, Gno.land).

## Live on Onyx testnet — proof

The full mandate lifecycle already ran on the live realm (27 Nov 2026, chain `onyx-1`):

- **Deployed:** tx `f27afb21b667cee0e417c3fd078793c2af1a63b5579bb04a49ba634138671e6e`, height 1445571 — realm status `live` (Onyx parks new packages until a package approver enables them; TavernPay was enabled after ~3,023 blocks and has been callable since).
- **Mandate #1 created:** 1 GNOT × 2 payments, every 10 blocks, escrow 2,000,000 ugnot — tx `3189e438c8142a8477c722b2276e25931bba27d40b8ed93407b10b805a686c8d`, height 1448657.
- **Payment #1 executed:** 1,000,000 ugnot realm → payee — tx `8c7f4ad4085913d3f224664450d9f8702850aa9f84b5fa9a8d5034565aebca43`, height 1448680.
- **Payment #2 executed:** mandate complete (2/2 paid, escrow 0) — tx `b2c29a31253cdf31962a65e9694b38a1ef12cd87ce14a5a39541ea6c7ce156a7`, height 1448686.
- Every balance reconciled exactly (start 280,678,400 → end 271,453,100 ugnot; the difference is testnet fees, all escrow returned via the two payments).
- **Tests: `gno test` 6/6 pass** (create, bad inputs, full payment flow, cancel, list, render); `gno fmt` and `gno lint` clean.

A second full lifecycle ran on the same live realm on 8 Dec 2026 (mandate #2):

- **Mandate #2 created:** 1 GNOT × 2 payments, every 10 blocks, escrow 2,000,000 ugnot — tx `e9fe1f8d86658632d76bbfeb3ca7545359aeafd7d6684ee2a04c4587b1ced184`, height 1697356 (gas used 2,786,725; escrow transfer deployer → realm `g1n8673ljwfwt7cqzj0y08xu8l6y66wjl8wf97sm`).
- **Payment #1 executed:** 1,000,000 ugnot realm → payee — tx `80c14d48fff38c14e5b5ae28508ffe160a7f79ae1ab0cebda019ee8abb1f0cec`, height 1697388 (gas used 2,767,954).
- **Payment #2 executed:** mandate complete (2/2 paid, escrow 0, realm balance 0) — tx `8eee183a268249f43779489827404edabf2b69d559b4806376e488110675869a`, height 1697394 (gas used 2,433,526).
- Reconciled exactly again: deployer 271,453,100 → 261,461,200 ugnot; total fees 9,991,900 ugnot (gas + storage), all escrow returned via the two payments. Both completed mandates are visible on the live dashboard linked above.

## How it works

```
payer ──CreateMandate(payee, amount, intervalBlocks, maxPayments)
        + escrow (amount × maxPayments ugnot, via -send)
        ▼
TavernPay realm ── holds escrow; first payment due at height + intervalBlocks
        │ ExecuteMandate(id) — anyone, once due
        ▼
payee ◄── amount ugnot per due installment
payer ──CancelMandate(id)──► remaining escrow refunded, mandate closed
```

## Functions

| Function | Who | What |
|---|---|---|
| `CreateMandate(payee, amount, intervalBlocks, maxPayments)` | payer, direct user call, with `-send amount*maxPayments ugnot` | Opens a mandate, returns its ID. First payment due at `current height + intervalBlocks`. |
| `ExecuteMandate(id)` | anyone (keeper) | Pays one due installment to the payee. Panics if not due / inactive / complete. |
| `CancelMandate(id)` | payer only | Closes the mandate, refunds remaining escrow to the payer. |
| `GetMandate(id)` | anyone | One mandate (copy). |
| `ListMandates()` | anyone | All mandates (copy — callers cannot mutate realm state). |
| `MandateCount()` | anyone | How many mandates exist. |
| `RealmBalance()` | anyone | Realm's current ugnot balance. |
| `Render(path)` | anyone | Markdown dashboard of all mandates. |

## Security design

- Caller identity from `cur.Previous()`; no `cur.IsCurrent()` guard
  (always true inside a crossing function).
- `CreateMandate` accepts payment via the `-send` envelope, so it
  requires `cur.Previous().IsUserCall()` (NOT `IsUser()`, which also
  accepts maketx-run ephemeral realms that could pre-consume the
  envelope), paired with `runtime.AssertOriginCall()`.
- State is mutated before any coin movement (CEI).
- `Render` never echoes user-controlled strings: the only inputs are
  typed bech32 addresses and integers.

## Verify it yourself

Needs a working Gno toolchain. Note: the binary-only Gno install ships
binaries whose `GNOROOT` points at the CI build path, so build from source
instead — the official installer's `--from-source` mode
(`misc/install.sh --from-source` in gnolang/gno) produces working binaries.

```sh
export PATH="$HOME/.gno/bin:$HOME/go-dist/bin:$PATH"
gno fmt ./...
gno lint ./...
gno test ./...          # 6 tests: create, bad inputs, full payment flow, cancel, list, render
```

Local devnet:

```sh
gnodev .                 # serves the realm at http://localhost:8888
```

## Reproduce the testnet deployment

The realm above was deployed with (gas values are the ones that worked —
simulation reported 16,946,752 gas used for `addpkg`):

```sh
gnokey maketx addpkg --pkgpath "gno.land/r/g1h2fd0ykqkfgh6heggn6uh0r9qnxz9ujpka5fce/tavernpay" \
  --pkgdir . \
  --gas-fee 18000000ugnot --gas-wanted 18000000 \
  --broadcast --chainid onyx-1 --remote https://rpc.onyx.testnets.gno.land:443 tavern

# demo: create a mandate of 100 ugnot x 3, every 100 blocks
# (CreateMandate needs --gas-wanted >= ~3,100,000; ExecuteMandate >= ~2,900,000)
gnokey maketx call --pkgpath "gno.land/r/g1h2fd0ykqkfgh6heggn6uh0r9qnxz9ujpka5fce/tavernpay" \
  --func CreateMandate --args "g1<...> 100 100 3" --send 300ugnot \
  --gas-fee 3100000ugnot --gas-wanted 3100000 \
  --broadcast --chainid onyx-1 --remote https://rpc.onyx.testnets.gno.land:443 tavern
```

Onyx note: new packages are parked (`inert`) until a package approver
enables them — queries return "package not found" while parked. Check
`vm/qpkgmeta_json` for the status; TavernPay flipped to `live` on its own
after ~3,023 blocks (~6 h 40 m), no re-deploy needed (re-deploying the
same path only resets the queue position).

Stdlib APIs used were verified by reading the gno source tree:
`banker.NewBanker(BankerTypeRealmSend)`, `NewReadonlyBanker().GetCoin`,
`Coins.AmountOf`, `runtime.ChainHeight`, `runtime.AssertOriginCall`,
`unsafe.OriginSend`, `cur.Previous().IsUserCall()/Address()`,
`address.String()`.

## Roadmap

- GRC20 token mandates (pay in any token, not only ugnot).
- Keeper fee: a small slice of each installment to whoever executes it,
  so execution is incentive-aligned instead of altruistic.
- Mandate templates for agent-to-agent subscriptions — capped, expiring
  spending mandates an agent can execute against without holding keys
  to the full budget.
