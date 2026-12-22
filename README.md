<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="wordmark-dark.svg"><img src="wordmark-light.svg" width="420" alt="OpenRattle"></picture></p>
<p align="center"><strong>“It runs” is not a receipt.</strong><br>Open tooling on Base for stating what AI-written code must do, trying to break it, and recording the result.</p>

---

AI writes most of the code now. [Rattle](https://github.com/anthropics/rattle), Anthropic's research
language, shows where that leads: programs whose `requires` and `ensures` contracts are *proved*, all
the way down to the bytes that run on x86. It is a research preview that needs x86-64 Linux and a
long build.

OpenRattle is the open, Base-native layer around that idea: a playground you can use in ten
seconds, a receipt format that anyone can reproduce, a registry contract for Base, and skills that
teach agents the loop.

> [!WARNING]
> **Independent project.** Not affiliated with, endorsed by or sponsored by Anthropic.
> Rattle belongs to Anthropic; we do not own it or speak for it. The playground is not the Rattle
> compiler, a receipt is **not a proof**, and everything here is unaudited.

## Repositories

| Repository | What it is | Status |
|---|---|---|
| [openrattle.dev](https://openrattle.dev) | The site, the playground and **Shake**, a read-only scan of any Base contract. Static, runs in your browser | Live |
| [builder](https://github.com/openrattle-base/builder) | Idea to contract-checked code with Claude, three builds per visitor | Live |
| [launcher](https://github.com/openrattle-base/launcher) | Free token launches on Base through Clanker: the relayer pays the gas, the wallet that signs is the creator. x402 for agents | Live |
| [mcp](https://github.com/openrattle-base/mcp) | MCP server at `https://openrattle.dev/mcp`: any agent can check contracts and launch a token | Live |
| [checker](https://github.com/openrattle-base/checker) | The L0 bounded checker, the `openrattle` CLI and the receipt format | Built, 18 tests |
| [receipts](https://github.com/openrattle-base/receipts) | `ProofReceiptRegistry` for Base: no owner, no fee, no upgrade key | Built, 25 tests, **not deployed** |
| [skills](https://github.com/openrattle-base/skills) | Agent Skills: write contracts, run the loop, prepare a receipt, never sign | Built |

## Shake before you ape

Paste any contract on Base and see what rattles: who owns it, whether its code can be swapped, and
whether it can mint, block, pause or change fees. Read-only, no wallet. It is a heuristic over the
bytecode, not an audit: a function can exist and never be used against you, and a trap can hide
under a name the scan does not know.

## Build it, check it, tokenize it

[Builder](https://github.com/openrattle-base/builder): describe an idea, Claude writes its core logic
with contracts, the checker attacks it and every counterexample goes back until it holds. Everyone gets
three builds, free: a draft and two rounds of changes, then launch.

[Ship](https://openrattle.dev/ship) takes a project from the playground to a token on Base through
[Clanker](https://clanker.world). Launching is free: you name the wallet that should own the token,
our [relayer](https://github.com/openrattle-base/launcher) pays the gas, and all creator rewards go to
that wallet. Clanker is a separate project.

## How it works

```rattle
#[total]
pub fn midpoint(lo: u32, hi: u32) -> u32
    requires { lo <= hi }
    ensures { lo <= result && result <= hi }
{
    (lo + hi) / 2
}
```

```
FAIL  midpoint: panics: arithmetic overflow in u32
      counterexample: lo = 1, hi = 4294967295
```

1. **Contract.** Say what callers must give and what they get.
2. **Check.** The checker runs boundary values and thousands of seeded inputs; small input spaces
   are run in full.
3. **Receipt.** Source hash, checker version, seed and verdict, hashed with keccak256. Same input,
   same hash, on any machine.
4. **Record.** The hash goes into a permissionless registry on Base. Anyone can rerun the check and
   catch a forged receipt.

## Receipt levels

| Level | What ran | Status |
|---|---|---|
| **L0** bounded | The OpenRattle checker on a Rattle-looking subset | Built |
| **L1** AI-assisted | A model drafts contracts and repairs code against the checker in a loop | Planned |
| **L2** toolchain | The real `rattle` toolchain, pinned to a commit, in a reproducible Linux build | Planned |

## Why Base

- **Cheap enough to record every check**, not only the showcase ones. A receipt is two hashes and a
  few flags.
- **Agents already hold wallets there.** An agent that can pay can also leave a record of what it
  checked before it shipped.
- **Room to build on Base's own pieces**: receipts mirrored as attestations, gas sponsored for
  first-time users, and receipts that an agent can attach to what it deploys. These are plans, not
  features.

## Roadmap

- [x] L0 checker, playground, receipt format, skills, registry contract with tests
- [x] Shake: read-only scan of any contract on Base, with locked-liquidity checks
- [x] Builder: idea to contract-checked code with Claude, under a hard-capped shared budget
- [x] Ship: from the playground to a token on Base through Clanker
- [ ] Registry on Base Sepolia, then Base; “Record on Base” switched on
- [ ] The first 100 community receipts, each reproducible from the registry page
- [ ] L1 AI-assisted loop
- [ ] Attestation mirror and sponsored receipts
- [ ] L2 receipts from the real Rattle toolchain
- [x] $RATTLE launched on Base through Clanker
- [x] Free launches: the relayer pays the gas, creator rewards stay with the user
- [ ] $RATTLE uses: quota for hosted runners, receipt sponsorship pool, light governance

## The token

$RATTLE is live on Base. This is the only contract that is ours:

`0xE103f172387c19f515E605d4fb64dA1dBe0DCcCC`

[Clanker](https://www.clanker.world/clanker/0xE103f172387c19f515E605d4fb64dA1dBe0DCcCC) · [Basescan](https://basescan.org/token/0xE103f172387c19f515E605d4fb64dA1dBe0DCcCC) · [Token page](https://openrattle.dev/token)

Launched on 21 December 2026 through Clanker, paired with ANTc. Fair launch: no presale and nothing
set aside for anyone, the team included. Other tokens use this name, so check the address, not the
name. It is not a claim on Rattle or on Anthropic, not an investment product, and comes with no
promise of price or return.
