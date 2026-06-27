# Ritual Sovereign Agent — Deploy

My deployment of a **sovereign autonomous agent** on the **Ritual testnet**, using a small,
wallet-confirmed static dApp ("Agent Builder"). This repo contains the front-end I used to
deploy and manage the agent, plus notes documenting the deployment and how Ritual agents work.

> **Credits / Attribution:** The dApp code in this repository is based on
> [**UfukNode/Ritual-Agent-Deploy**](https://github.com/UfukNode/Ritual-Agent-Deploy) (MIT License).
> Original copyright © 2026 UfukNode — see [`LICENSE`](LICENSE). I reused it to deploy my own agent
> and added this README with my deployment details and notes.

---

## My Deployment

| Field | Value |
| --- | --- |
| Network | Ritual testnet (chain ID `1979`) |
| Agent type | **Sovereign** |
| Agent address | [`0xE725186648B3521550701F32cDeAE2Ca8994a1Cb`](https://explorer.ritualfoundation.org/address/0xE725186648B3521550701F32cDeAE2Ca8994a1Cb) |
| Deploy salt | `ETH buyer agent` |
| State | `Armed` |
| Factory | `SovereignAgentFactory` (`0x9dC4C054e53bCc4Ce0A0Ff09E890A7a8e817f304`) |

The agent was deployed by calling `deployHarness(salt)` on the Ritual `SovereignAgentFactory`,
which uses CREATE2 to produce a deterministic agent ("harness") contract. The agent is then
funded and armed; once armed, the Scheduler wakes it at regular intervals to run a CLI agent
inside a TEE.

### My agent on the Ritual explorer

![My agent on the Ritual explorer](screenshots/agent-explorer.png)

> The deployed agent contract (`0xE725…a1Cb`) on the Ritual explorer — `10,822` bytes of
> bytecode, compiled with `solc v0.8.28`. It shows as an *Unverified Contract* because the
> harness source is produced by Ritual's `SovereignAgentFactory` and is not published, so it
> can't be source-verified by the deployer.

---

## Sovereign vs Persistent Agents

Ritual has two kinds of autonomous agents. Mine is **Sovereign**.

| | **Sovereign** (mine) | **Persistent** |
| --- | --- | --- |
| What | A self-waking **on-chain contract** | An off-chain **Docker container** running in a TEE |
| Execution | One-shot CLI run per scheduled wake-up | Continuous process |
| Wake-up | Scheduler fires `wakeUp()` at set blocks | Heartbeat + dead-man's-switch (auto-revival if it goes silent) |
| Cost | Paid per execution from `RitualWallet` | Min. balance for heartbeat transactions |
| Lifecycle | Runs until funds run out or `maxBlock` | Revived from checkpoint if it fails |

Both share the same guarantee: **the agent lives as long as it has funds** — to kill it you'd
have to take the whole network down.

![Autonomous Agents on the Ritual explorer](screenshots/autonomous-agents.png)

> The Ritual explorer's *Autonomous Agents* dashboard: Persistent agents are rare and heavy
> (continuous TEE containers), while Sovereign agents — like mine — are the common, lighter,
> periodically-waking kind.

---

## A Note on Verification

This agent shows as an **Unverified Contract** on the explorer, and that's expected. The
harness bytecode is produced by Ritual's `SovereignAgentFactory`, and its Solidity source is
**not published** (Ritual's GitHub org has no public repos, and the metadata is not pinned to
IPFS). Blockscout source-verification requires submitting the exact source + compiler settings,
which only Ritual has — so a deployer cannot verify it themselves. The compiler version is
known from the bytecode metadata: **`solc v0.8.28`**.

Verification is also **not required** for Genesis-1000 eligibility, which is matched from
on-chain deploy data rather than verified source.

![Verify & Publish form on the Ritual explorer](screenshots/verify-form.png)

---

## Run Locally

Static server (no build needed):

```bash
npm start
# open http://127.0.0.1:5173
```

For development (Node.js `20.19+` or `22.12+`):

```bash
npm install
npm run dev
```

Build a static bundle:

```bash
npm install
npm run build   # output in dist/
```

## How To Use

1. Connect a wallet and switch to **Ritual testnet** when prompted.
2. Use the **Faucet** for test RITUAL if needed.
3. Fill in the prompt, model, **salt**, deposit, and lock blocks.
4. Click **Preview** to compute the deterministic agent address.
5. Click **Deploy + Arm** and confirm the wallet transactions.
6. Later, use **Agents → Scan by Salt** (same salt) or paste the agent address to find it again.

> A different `salt` produces a different deterministic agent address.

## Ritual Network

| Network | Chain ID | RPC |
| --- | --- | --- |
| Ritual testnet | `1979` | `https://rpc.ritualfoundation.org` |

| Resource | Link |
| --- | --- |
| Explorer | https://explorer.ritualfoundation.org |
| Faucet | https://faucet.ritualfoundation.org |
| Docs | https://docs.ritualfoundation.org |

## Security Notes

This app is intentionally small and wallet-confirmed: no private-key/seed input, no backend,
no database, no analytics, only Ritual testnet transaction requests. Use a **burner testnet
wallet**. See [`SECURITY.md`](SECURITY.md). The original upstream README is kept as
[`UPSTREAM_README.md`](UPSTREAM_README.md).

## License

MIT — see [`LICENSE`](LICENSE). Original work © 2026 UfukNode
([UfukNode/Ritual-Agent-Deploy](https://github.com/UfukNode/Ritual-Agent-Deploy)).
