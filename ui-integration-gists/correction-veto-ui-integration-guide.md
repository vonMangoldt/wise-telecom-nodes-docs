# Correction Veto - UI Integration Guide

Let a user refuse a change of referrer that the protocol operator proposed. Covers the World Mobile vaults `usdc`,
`usdt` and `usdg` on Ethereum, Base, Arbitrum and Robinhood Chain.

`cancelCorrectReferrer()`, `proposedCorrection()`, `correctionQueuedAt()`, `ReferralCorrectionProposed`

## Core Concept

A user's referrer can only be changed with the user's consent. The operator (master in the code) may propose a
different referrer with `proposeCorrectReferrer`, which opens a three day window. During the window the user can
cancel it unilaterally, and so can the operator. Only after the three days may the operator execute it. The same
lane attaches a referrer to a user who never named one.

```
ReferralCorrectionProposed(user, oldReferrer, newReferrer, queuedAt)   ->  show a cancel button until queuedAt + 3 days
cancelCorrectReferrer(user)                                            ->  the proposal is gone
ReferralCorrectionExecuted                                             ->  the change took effect, for the future only
```

A correction takes effect for the future only: everything already priced at the hub stays with the old referrer.

## 1. Listen for a proposal

```javascript
const registry = new web3.eth.Contract(REGISTRY_ABI, REGISTRY);   // the registry of the user's chain

registry.events.ReferralCorrectionProposed({ filter: { user: userAddress } })
    .on('data', (e) => {
        const { oldReferrer, newReferrer, queuedAt } = e.returnValues;
        const deadline = Number(queuedAt) + 3 * 24 * 3600;
        // show: "a change of referrer to newReferrer is proposed; you can cancel it until deadline"
    });
```

For a user who already has a referrer the proposal appears on the chain whose rank the user's key carries, which
is the chain of the user's earliest referral deposit or of the last correction. For a user without a referrer it
may appear on any chain.

## 2. Read a pending proposal

```javascript
const ZERO = '0x0000000000000000000000000000000000000000';
const [proposed, queuedAt] = await Promise.all([
    registry.methods.proposedCorrection(userAddress).call(),
    registry.methods.correctionQueuedAt(userAddress).call()
]);
const pending = proposed !== ZERO;
const secondsLeft = pending ? Number(queuedAt) + 3 * 24 * 3600 - Math.floor(Date.now() / 1000) : 0;
```

## 3. Cancel

```javascript
await registry.methods.cancelCorrectReferrer(userAddress).send({ from: userAddress });
```

### Parameters

| Parameter | Type | Meaning |
|---|---|---|
| `_user` | `address` | The user the proposal is open against. The caller must be that user or the operator. |

## Preconditions

```javascript
const latched = await registry.methods.correctionsLatched().call();   // true once the lane is closed for good on this chain
```

A proposal can only exist while the lane is open; once `correctionsLatched` reads true no new proposal can appear.

## Errors

| Error | Cause |
|---|---|
| `NoCorrectionProposed` | No proposal is open against the user. |
| `NotCorrectionParty` | The caller is neither the user nor the operator. |

## Events

```javascript
registry.events.ReferralCorrectionCancelled({ filter: { user: userAddress } })
    .on('data', (e) => { const { newReferrer, cancelledBy } = e.returnValues; });   // the user, the operator, or the registry itself

registry.events.ReferralCorrectionExecuted({ filter: { user: userAddress } })
    .on('data', (e) => { const { oldReferrer, newReferrer, syncKey } = e.returnValues; });   // zero oldReferrer: an assignment of a user who had none
```

`CorrectionsLatched()` fires once when the lane is closed on a chain.

## Gotchas

- **Three days, on chain time.** Compute the deadline from `queuedAt`, not from when the front end saw the event.
- **A referral deposit during the window kills the proposal.** The proposal is bound to the exact key the user held
  when it was made, so a new assignment drops it.
- **Watch the right chain.** The proposal for a user with a referrer is made on the chain of the user's key; read
  `getReferrerPair(user).rank` to know which registry to watch.
- **Nothing already paid changes.** Weeks priced under the old referrer stay with the old referrer.
- **The registry can cancel too.** A mutual pair resolved by the registry drops the proposal and emits
  `ReferralCorrectionCancelled` with the registry as `cancelledBy`.
- **Watch the registry the vault names.** Read it with `getReferralRegistry()`. A proposal left open on a registry
  replaced on 2026-12-05 was not carried over and changes nothing.

## Addresses

| Contract | Address | Chain |
|---|---|---|
| Referral registry | `0x10784f5d59a6a3f58da1Bcdf6e41be8d85A8Ed3d` | Ethereum (rank 0) |
| Referral registry | `0xb1413B9f72e856f2aA7a91d68e6bdF00A0149b60` | Base (rank 1) |
| Referral registry | `0xE7A18B6296670284B78255Db25f3B4c98b885025` | Arbitrum (rank 2) |
| Referral registry | `0x53Ee1c8476eD5F805866fC48f577BaF756BB50C9` | Robinhood (rank 3) |

Read the registry from the vault with `getReferralRegistry()` rather than hardcoding it. The registries listed here
replaced the first registry of each chain on 2026-12-05 with the same functions, events and errors and with its
records copied over; the earlier addresses serve no vault any more.
