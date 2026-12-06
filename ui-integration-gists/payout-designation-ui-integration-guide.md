# Payout Designation - UI Integration Guide

Let a referrer say which mainnet address its commission is paid to, per source chain. Covers the World Mobile
vaults `usdc`, `usdt` and `usdg` on Ethereum, Base, Arbitrum and Robinhood Chain.

`setPayoutAddress()`, `pushPayoutAddress()`, `quotePushPayoutFee()`, `getPayoutDesignation()`, `payoutAddressOf()`

## Core Concept

Commission accrues at the hub on Ethereum mainnet per source chain and referrer, and is always paid in USDC on
mainnet. Every bucket pays the referrer's own address on mainnet unless the referrer sets another: the mainnet bucket
through the hub, a Base, Arbitrum or Robinhood bucket through a designation made on that chain that has reached
the hub. A contract wallet designates on the spoke, because the same address on mainnet may be undeployed or
belong to someone else.

```
spoke chain:  registry.setPayoutAddress(payout)   ->  travels with the next flush of the book
              registry.pushPayoutAddress(owner)   ->  or at once, for the quoted CCIP fee
mainnet:      hub.setPayoutAddress(payout)        ->  redirects the mainnet bucket
hub:          payoutAddressOf(chainId, owner)     ->  the address a claim of that bucket pays
```

The newest designation wins at the hub. A designation of the zero address is valid and pays the referrer's own
address on mainnet.

## 1. See which buckets need a designation

```javascript
const reader = new web3.eth.Contract(READER_ABI, READER);          // mainnet
const CHAINS = [1, 8453, 42161, 4663];
const b = await reader.methods.claimablesOf(referrer, CHAINS).call();
const needsDesignation = CHAINS.filter((_, i) => b.amounts[i] !== '0' && b.payouts[i] === ZERO);
```

## 2. Designate on the spoke chain

```javascript
const registry = new web3.eth.Contract(REGISTRY_ABI, REGISTRY_OF_THAT_CHAIN);   // on Base, Arbitrum or Robinhood
await registry.methods.setPayoutAddress(mainnetPayout).send({ from: referrer });
```

The designation is recorded under the caller's address. It travels to the hub with the next flush of the
referrer's book on that chain.

## 3. Push it now

```javascript
const fee = await registry.methods.quotePushPayoutFee(referrer).call();
await registry.methods.pushPayoutAddress(referrer).send({ from: anyAddress, value: fee });
```

Anyone may push any owner's designation for the quoted CCIP fee; excess is refunded.

## 4. Redirect the mainnet bucket

```javascript
const hub = new web3.eth.Contract(HUB_ABI, HUB);   // mainnet
await hub.methods.setPayoutAddress(mainnetPayout).send({ from: referrer });
```

### Reads

| View | Chain | Returns |
|---|---|---|
| `getPayoutDesignation(address _owner)` | spoke registry | `(address payout, uint256 stamp)`, the stamp is `(setAt << 8) \| rank`. |
| `payoutAddressOf(uint256 _chainId, address _owner)` | hub | The address a claim of that bucket pays; the owner itself until a designation from that chain has landed. |
| `payoutStamp(uint256 _chainId, address _owner)` | hub | The stamp the hub holds for that bucket; zero means none. |

## Preconditions

```javascript
const payoutHub = await registry.methods.payoutHub().call();   // must be nonzero before a push
```

A designation on the registry needs no precondition beyond a non vault caller; a push needs the registry's payout
route set and the fee.

## Errors

| Error | Cause |
|---|---|
| `InvalidPayoutOwner` | A vault address tried to designate. |
| `PayoutStampNotNewer` | A second designation in the same second; wait one block. |
| `NothingToPush` | No designation to push for that owner. |
| `InsufficientPushFee` | The value sent is below `quotePushPayoutFee`. |
| `PayoutHubNotSet` | The registry's payout route is not set. |
| `PushRefundFailed` | The excess fee could not be returned to the caller. |

## Events

```javascript
// on the spoke registry
registry.events.PayoutAddressSet({ filter: { owner: referrer } })
    .on('data', (e) => { const { payout, stamp } = e.returnValues; });
registry.events.PayoutPushed({ filter: { owner: referrer } })
    .on('data', (e) => { const { payout, stamp, messageId } = e.returnValues; });

// on the hub (mainnet): the designation landed for a bucket
hub.events.PayoutAddressSet({ filter: { owner: referrer } })
    .on('data', (e) => { const { chainId, payout } = e.returnValues; });
```

`DesignationPushReceived` and `FlushDesignationSkipped` on the hub show a push arriving or a stale designation
word being rejected.

## Gotchas

- **A contract wallet on a spoke chain must designate.** Its address on mainnet may be nobody's, or someone
  else's. Designate a nonzero mainnet address it controls.
- **The newest designation wins.** A later stamp replaces an earlier one at the hub; two in the same second revert.
- **Offer the push button when a designation is set on the spoke but the hub still pays the referrer's own address.**
  Otherwise the designation waits for the next flush of the book.
- **The zero address is a valid designation.** It pays the referrer's own address on mainnet.
- **The hub's own `setPayoutAddress` only moves the mainnet bucket.** Spoke buckets take their designation from
  their own chain.
- **Designate on the registry the vault names.** Read it with `getReferralRegistry()`. A registry replaced on
  2026-12-05 still accepts a designation and a push, but no flush carries it; a referrer whose designation the
  current registry does not show sets it again there.

## Addresses

| Contract | Address | Chain |
|---|---|---|
| Referral registry | `0xb1413B9f72e856f2aA7a91d68e6bdF00A0149b60` | Base (8453) |
| Referral registry | `0xE7A18B6296670284B78255Db25f3B4c98b885025` | Arbitrum (42161) |
| Referral registry | `0x53Ee1c8476eD5F805866fC48f577BaF756BB50C9` | Robinhood (4663) |
| Referral registry | `0x10784f5d59a6a3f58da1Bcdf6e41be8d85A8Ed3d` | Ethereum (1) |
| Referral hub | `0x68D207E22037d1B0764a509C16c08310C539ce94` | Ethereum |
| `ReferralHubReader` | `0xab91590fe31c0e800454B2f2ba3D4E3a355D3113` | Ethereum |

The hub pays USDC, 6 decimals. The registries listed here replaced the first registry of each chain on 2026-12-05
with the same functions, events and errors and with its designations copied over.
