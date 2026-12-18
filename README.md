# RWA bond tokenization

A tokenized fixed-coupon bond on Canton, written in Daml. It covers issuance, KYC-gated
transfers, freezing and pausing, coupon payments and redemption at maturity.

The holding and transfer model follows [CIP-56](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md):
holdings are UTXOs, transfers are two-step offers, and the registrar shares reference data
through explicit disclosure. The package is self-contained and does not implement the
Splice interface packages (see [Roadmap](#roadmap)).

## Parties

| Party     | Real-world role                     | What it does here                                                 |
| --------- | ----------------------------------- | ----------------------------------------------------------------- |
| Registrar | Transfer agent, securities registry | Onboards investors, mints, freezes, pauses, pays coupons, redeems |
| Issuer    | The company that borrows            | Proposes the bond and requests minting                            |
| Investor  | Bondholder                          | Holds, splits, merges and transfers units                         |

## Templates

| Module            | Template                 | Signatories         | Purpose                                                  |
| ----------------- | ------------------------ | ------------------- | -------------------------------------------------------- |
| `Bond.Instrument` | `BondInstrumentProposal` | issuer              | Issuer asks a registrar to administer a bond             |
|                   | `BondInstrument`         | registrar, issuer   | Terms and the `paused` flag                              |
| `Bond.Holding`    | `InvestorAccountRequest` | investor            | Investor asks to be onboarded                            |
|                   | `InvestorAccount`        | registrar, investor | Allowlist entry, `frozen` flag, consent to receive mints |
|                   | `BondHolding`            | registrar, owner    | A number of bond units                                   |
|                   | `BondTransferOffer`      | registrar, sender   | Units escrowed until the receiver accepts                |
| `Bond.Issuance`   | `MintRequest`            | issuer              | Issuer asks the registrar to issue units                 |
| `Bond.Payment`    | `LifecyclePayment`       | registrar           | A coupon or redemption amount owed to a holder           |

## Workflows

```mermaid
sequenceDiagram
    participant I as Issuer
    participant R as Registrar
    participant A as Alice
    participant B as Bob
    I->>R: BondInstrumentProposal
    R->>R: Accept → BondInstrument
    A->>R: InvestorAccountRequest
    R->>A: Approve → InvestorAccount
    I->>R: MintRequest
    R->>A: Approve → BondHolding (via InvestorAccount_Credit)
    R-->>A: disclose BondInstrument
    A->>B: BondHolding_Transfer → BondTransferOffer
    B->>B: BondTransferOffer_Accept → BondHolding
    R->>A: BondHolding_PayCoupon → LifecyclePayment
    R->>A: BondHolding_Redeem at maturity → LifecyclePayment
```

### Why transfers use explicit disclosure

Alice must prove that the bond is not paused, but she is not a stakeholder of the
`BondInstrument`. The registrar discloses that contract to her, and she passes it in the
transfer. Inside the choice, the registrar's signature on her holding authorizes the
fetch. This is the same job the CIP-56 choice-context endpoint does for wallets.

### Coupons

Each holding records `couponsPaidThrough`, the latest coupon already paid on its units.
The field travels through splits, merges and transfers, and minting sets it to the last
coupon already due. So each unit receives each coupon at most once, whoever holds it.
Units sitting in a pending `BondTransferOffer` are paid once the offer is accepted or returned.

## Security model

What the contracts enforce:

- A holding needs both the registrar and the owner to sign. Neither can create units alone.
- Only investors with an approved, unfrozen account can receive units, by mint or transfer.
- A frozen investor cannot send units. A paused instrument blocks mints, transfers and acceptance.
- Every fetched contract is checked against what the choice expects: instrument id, owner, registrar.
- Coupons are paid in date order, once per unit, and only after their date. Redemption needs all coupons paid and maturity reached.

The registrar is a trusted party, as a transfer agent is in traditional markets.
`MintRequest` is the audited path for issuance, but the registrar can also credit units
directly through `InvestorAccount_Credit`, and it alone pays coupons and redeems.

What the registrar must do, because Daml 3 has no contract keys to enforce it:

- Keep one active `BondInstrument` per `instrumentId`.
- Keep one active `InvestorAccount` per investor, so a freeze applies everywhere.

Known gaps, left out to keep the example small:

- No supply cap and no forced transfer or clawback by the registrar.
- A registrar cannot cancel a pending offer after freezing its sender.
- Cash does not move here. `LifecyclePayment` records the obligation; the
  [dvp-settlement](../dvp-settlement) project shows how to settle against cash atomically.

## Build and test

Requires [DPM](https://docs.canton.network/sdks-tools/cli-tools/dpm), the Daml SDK 3.5.2
and JDK 17 or later. To use another SDK version, change `sdk-version` in both
`daml.yaml` files.

```bash
cd main && dpm build
cd ../test && dpm test
```

The test package depends on the main package's DAR, so build `main` first.

| Test                                             | Checks                                      |
| ------------------------------------------------ | ------------------------------------------- |
| `test_transferAndAccept`                         | Escrow, then delivery to the receiver       |
| `test_transferWithoutDisclosureFails`            | Instrument must be disclosed                |
| `test_rejectAndWithdrawReturnUnits`              | Units return to the sender                  |
| `test_receiverWithoutAccountCannotAccept`        | Allowlist                                   |
| `test_expiredOfferCannotBeAccepted`              | Offer deadline                              |
| `test_cannotTransferMoreThanHeld`                | Amount bounds                               |
| `test_frozenAccountCannotReceiveOrSend`          | Blocklist, then unfreeze                    |
| `test_frozenAccountCannotBeCredited`             | No minting to frozen accounts               |
| `test_pausedInstrumentBlocksMintAndTransfer`     | Pause and resume                            |
| `test_onlyRegistrarCanCredit`                    | Investors cannot mint to themselves         |
| `test_holdingsNeedRegistrarAndOwner`             | Two-signatory holdings                      |
| `test_strangerCannotMoveHolding`                 | Only the owner can transfer                 |
| `test_splitAndMerge`, `test_cannotMergeWithSelf` | UTXO management                             |
| `test_couponsAndRedemption`                      | Coupon order, no double payment, redemption |
| `test_redemptionBeforeMaturityFails`             | Maturity check                              |
| `test_couponStatusTravelsWithTransfers`          | Buyers cannot claim paid coupons            |
| `test_unitsMintedAfterCouponDateSkipThatCoupon`  | Mid-life mints                              |

## Roadmap

- Implement the Splice `HoldingV1` and `TransferInstructionV1` interfaces, so that
  Canton wallets can see and move these units.
- Add a supply cap and a registrar clawback with an audit reason.
