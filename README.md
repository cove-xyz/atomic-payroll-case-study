# Atomic Payroll

One onchain transaction on Base that sells just enough treasury ETH to cover a USDC payroll shortfall, pays every employee exactly, and hands finance a payroll register and a balanced journal entry. Everyone gets paid or nobody does.

> Case study. The code is private; this repo describes the work.

## The problem

A crypto-native company often holds its treasury in more than one asset. Payroll goes out in USDC, but on payday the USDC balance may be short while the rest of the treasury sits in ETH.

The usual fix is a chain of separate steps: someone sells ETH, waits, checks the fill, then sends a dozen transfers. Each step can fail on its own. A swap that fills badly, a transfer that reverts halfway through the list, or a price that moves between steps leaves the books half-done: some people paid, some not, and an ETH sale nobody approved at that price.

Finance then has to rebuild what happened from block explorers so the accountants can post it.

The goal was a weekend MVP for an internal demo. It had to show that a programmable onchain execution layer (the company's own product) can collapse all of that into one all-or-nothing transaction with accounting output built in.

## What I built

- **CSV in.** Upload a payroll file (name, wallet, amount, department, memo). Every row is validated before anything touches the chain: bad addresses, duplicates, zero amounts, too many decimals, the treasury paying itself.
- **Treasury view.** Shows whether USDC on hand covers the run or how much ETH must be sold, with a live quote read straight from the pool.
- **One program, one transaction.** A short onchain program validates the list, sells WETH only if USDC is short, checks the average fill against a floor finance approved, pays each payee, confirms each one received the exact amount, and returns everything that moved.
- **Rehearsal before send.** The exact transaction is simulated against current chain state. The review screen shows per-payee moves, rate vs floor, and "12 of 12 exact" before anyone signs. It is re-simulated on the latest block right before sending.
- **Refusal on bad prices.** If the fill would be worse than the approved floor, the rehearsal refuses ("nobody will be paid") and nothing is signed.
- **Payroll register and journal entry.** After confirmation, the app reads what actually landed from the mined transaction and exports a register (owed vs received, tx hash, block, timestamps) and an ERP-ready journal entry keyed to the tx hash.
- **Maker-checker approval (API only).** A simulated run can become a signed-transaction request: one key approves, a named preparer releases it and pays gas, the approver can cancel by nonce, and any edit after signing is rejected by signature check.
- **A one-button demo.** Three acts on the real chain with projector-sized captions: payday covered, payday short (sells ETH, pays everyone, one hash), and the guardrail refusing. A reset stage pulls the funds back so the show can run again.
- **Reclaim and reset programs.** One transaction pulls every demo payee's USDC back using signed permits (payees hold no ETH), and another buys the ETH back, so rehearsals reuse the same small balance.

## Architecture

```mermaid
flowchart LR
    CSV[Payroll CSV] --> Parse[Validation and exact-integer finance core]
    Parse --> Quote[Pool price reader]
    Quote --> Limits[Swap limits: sell cap, price limit, fill floor]
    Limits --> Sim[Simulator: dry-run of the exact transaction]
    Sim -->|ok| Review[Review screen]
    Sim -->|reverts| Refuse[Refusal shown, nothing signed]
    Review --> Resim[Re-simulate on latest block]
    Resim --> Exec[Execution layer on Base]
    Vault[(Encrypted seed vault)] --> Exec
    Exec --> Prog[Payroll program: validate, swap if short, pay, verify]
    Prog --> Pool[WETH/USDC DEX pool]
    Prog --> Payees[Payee wallets]
    Exec --> Receipt[Receipt decoder: return data plus Transfer logs]
    Receipt --> Register[Payroll register CSV]
    Receipt --> JE[Journal entry CSV for the ERP]
    Receipt --> DB[(Local run store)]
```

A Next.js app does everything off-chain: parsing, quoting, simulation, signing and exports. The onchain part is one short program run by the execution layer from a treasury contract the company owns. The program returns a compact byte record (sold, bought, total, each payee's measured receipt, remaining float), so the same decoder serves the rehearsal and the confirmed run.

## Engineering decisions worth noting

- **Atomicity lives in the program, not the app** → every check is a `require` inside the one transaction: duplicates, zero amounts, pool exists, enough WETH, fill at or above the floor, swap covered the total, each payee's balance rose by exactly what they're owed. Any failure reverts the whole thing, so there is no partial-payroll state to clean up.
- **Two price guards, not one** → the swap has a pool price limit so it can't walk the book, and separately the program checks the *average* fill against finance's floor. The guardrail demo sets the floor above market but leaves the pool limit at market, so the swap really runs and the average-fill check is what refuses it. Otherwise the refusal would come from an unrelated "not enough WETH" path and prove the wrong thing.
- **Measure what arrived, don't trust what was sent** → for each payee the program reads the balance before and after the transfer and requires the difference to equal the amount owed. The register is then built from the mined transaction's Transfer logs, not from the input file.
- **Simulation is the real transaction** → instead of a separate simulator service, the app does a dry-run call of the exact signed payload plus a gas estimate. The program's return value gives per-payee moves directly. One less process to keep alive on stage, and what you rehearse is byte-for-byte what you send.
- **Re-simulate on the latest block before sending** → the price can move between review and approval. Execute re-runs the simulation on the newest block and refuses if it would now revert. A client-side block-number cache spanned two Base blocks, so caching was turned off for that call.
- **No floating point anywhere in the money path** → amounts are integers in token base units or cents. CSV amounts with more decimals than the token are rejected, not rounded. The journal entry computes realized gain or loss from the already-rounded legs, so it balances to the cent by construction (unit-tested with a gain, a loss, and a no-swap run).
- **Accounting is config, not code** → the account mapping (payroll expense by department, USDC, WETH, ETH, gain/loss, transaction fees) lives in one config file, marked as proposed until accounting signs off. The entry refuses to post an ETH sale without a carrying value, because inventing one would misstate the gain.
- **Wallet safety for a demo that touches mainnet** → one recovery seed, encrypted at rest (scrypt + AES-GCM), with a backup gate that asks for three of the words back. The app refuses to boot if the registry exists but the vault doesn't, or if the registry belongs to a different seed, and never writes a new seed over an existing one. Payee identities are derived deterministically, so a lost local database rebuilds identically.

### Fork testing and end-to-end

- **Fork tests replay recorded chain state.** The payroll and reclaim programs are tested against a copy of Base pinned at a fixed block, recorded once from an RPC and replayed offline after that. Each test snapshots and reverts, so cases are isolated. Cases: covered by USDC (no swap), needs conversion, floor too high (reverts, moves nothing), not enough WETH, each bad-input revert with its own message, 50 payees with conversion (records gas), and wrapping native ETH in the same transaction.
- **A live fork for the app.** One command forks Base at the latest block, keeps mining a block every two seconds so the UI behaves like a real chain, exposes a local endpoint that funds any address by impersonation, and starts the app pointed at it. No real money.
- **Playwright e2e on that fork.** The whole flow driven through the UI with no manual input: create vault, back up the seed, fund, deploy, generate payees, load payroll, simulate, execute, receipt, both exports, the refusal, and reclaim, with screenshots at each stage.
- **A preflight script** checks that the execution layer's contracts are deployed on Base mainnet and that the programs compile, writing the result to a file.

### Traps found along the way

- **Smart-account-delegated wallets break permit signatures.** The well-known public test mnemonic's accounts carry EIP-7702 delegations on Base mainnet, so USDC validates their permits against the delegate contract and rejects them. Tests and demo payees use a fresh private seed instead; a real payee with a delegated wallet would fall back to plain transfers.
- **Swap direction on Base.** WETH is token0 in the pool, so selling it moves the price down and the price limit sits below the quote. Getting this backwards fails silently as "sold nothing inside the limit"; the fork tests pin it.
- **Compiler quirks** in the program language (balance reads chained onto locals, relative imports) were each worked around and written down so the next person doesn't lose an hour to a misleading error.
- **Fork gas costs mislead.** The local fork's base fee is far above Base's, so dollar gas figures on the fork are overstated by about 100×. The receipt adds Base's L1 data fee only when the RPC reports it.

## Outcome

- Built over one weekend and proven on a mainnet fork: all unit tests, fork tests and the Playwright e2e pass. A 12-person payroll that needs an ETH sale settles in one transaction of roughly a million gas, and 50 payees with conversion fit comfortably.
- It was not run on Base mainnet; that step was waiting on a small funding deposit. The execution layer's contracts were confirmed live on mainnet, and the app's mainnet path is the same code as the fork path.
- The demo shows a finance team what replaces a manual sell-then-pay sequence: one hash, one swap, every employee paid exactly, a refusal when the price is wrong, and a register and journal entry that post as-is.
- Not built: the approval UI (the backend and all five actions are fork-verified), and connecting an external wallet instead of the generated treasury owner.

## Stack

- TypeScript on Node 24, Next.js 15 (App Router), React 19, Tailwind v4
- viem for chain reads, simulation and signing
- The company's onchain execution layer SDK and its program language, plus its fork-testing harness
- SQLite (better-sqlite3) for runs, a local encrypted vault for keys
- Vitest (unit and fork tests), Playwright (e2e)
- Base mainnet, WETH, USDC, a concentrated-liquidity DEX pool
- Runs locally; not deployed
