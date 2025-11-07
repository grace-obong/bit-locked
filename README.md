# **BitLocked Protocol**

*Transform idle Bitcoin into productive capital through trustless collateralization.*

---

## **Overview**

**BitLocked** bridges Bitcoin’s store-of-value foundation with the utility of decentralized finance. It enables users to **lock BTC as collateral**, **mint stablecoin loans**, and **retain exposure to BTC price appreciation** — all through Bitcoin-anchored smart contracts operating on the **Stacks Layer 2**.

Every state transition within BitLocked is anchored and settled on Bitcoin’s base layer, ensuring **Bitcoin-level security guarantees** while enabling **programmable financial utility** via Clarity smart contracts.

---

## **Key Features**

* 🏦 **BTC-Backed Loans:** Lock Bitcoin as collateral and access liquidity without selling.
* ⚖️ **Trustless Collateralization:** Algorithmically managed collateral ratios enforce on-chain solvency.
* 💸 **Stablecoin Minting:** Borrowers receive stablecoin loans proportional to their collateral value.
* 🔐 **Bitcoin Settlement:** All contract state transitions settle to Bitcoin via Stacks Layer 2.
* 📊 **Dynamic Risk Parameters:** Admin-adjustable collateral ratio and liquidation thresholds.
* 📈 **Transparent Price Oracles:** On-chain price feed updates for collateral valuation.

---

## **System Overview**

At a high level, BitLocked operates as a **non-custodial Bitcoin-collateralized lending system** built on the **Stacks blockchain**.
The protocol involves three primary actors:

1. **Borrowers** — lock BTC and mint stablecoin loans.
2. **Liquidators** — maintain system solvency by liquidating undercollateralized positions.
3. **Protocol Administrators** — manage key system parameters such as collateral ratios and price feeds.

**Workflow Summary:**

1. The protocol is **initialized** by the contract owner.
2. The borrower **locks BTC** into the system as collateral.
3. The borrower **requests a loan** denominated in stablecoin.
4. The protocol verifies **collateral adequacy** using the on-chain price oracle.
5. If the collateral ratio drops below the liquidation threshold, the position can be **liquidated**.
6. Loans can be **repaid** at any time to unlock the collateral.

---

## **Contract Architecture**

### **1. Core Configuration**

The protocol maintains configuration and operational parameters through data variables:

* `platform-initialized` — contract readiness flag.
* `minimum-collateral-ratio` — minimum required ratio for loan issuance.
* `liquidation-threshold` — trigger level for liquidation.
* `platform-fee-rate` — adjustable platform fee parameter.

---

### **2. Loan Registry**

Loan lifecycle data is managed via two maps:

* **`loans`**

  ```clarity
  { loan-id: uint } => {
      borrower: principal,
      collateral-amount: uint,
      loan-amount: uint,
      interest-rate: uint,
      start-height: uint,
      last-interest-calc: uint,
      status: (string-ascii 20)
  }
  ```

* **`user-loans`**

  ```clarity
  { user: principal } => { active-loans: (list 10 uint) }
  ```

This structure supports multiple loans per user and ensures loan-specific lifecycle management.

---

### **3. Price Oracle**

The **`collateral-prices`** map stores real-time price data for supported assets:

```clarity
{ asset: (string-ascii 3) } => { price: uint }
```

Only the contract owner can update the feed, ensuring controlled and authenticated data flow.

---

### **4. Protocol Metrics**

Cumulative statistics are tracked for transparency:

* `total-btc-locked` — aggregate BTC collateral in the system.
* `total-loans-issued` — total loan count, serving as a global loan ID tracker.

---

## **Key Functions**

### **Administrative Functions**

| Function                       | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| `initialize-platform`          | Initializes platform configuration (owner-only).  |
| `update-collateral-ratio`      | Adjusts minimum collateral ratio.                 |
| `update-liquidation-threshold` | Modifies liquidation trigger threshold.           |
| `update-price-feed`            | Updates asset prices via the oracle (owner-only). |

---

### **User Functions**

| Function             | Description                                            |
| -------------------- | ------------------------------------------------------ |
| `deposit-collateral` | Deposits BTC as collateral.                            |
| `request-loan`       | Opens a new loan position, minting stablecoin.         |
| `repay-loan`         | Repays the principal + interest to reclaim collateral. |

---

### **Risk Management**

| Function             | Description                                                    |
| -------------------- | -------------------------------------------------------------- |
| `check-liquidation`  | Evaluates a loan’s collateral ratio vs. liquidation threshold. |
| `liquidate-position` | Force-closes undercollateralized loans.                        |

---

## **Data Flow (Simplified)**

```
[User Wallet] 
     │
     ▼
[Deposit Collateral]
     │
     ▼
[Loan Request] ──> [Collateral Validation] ──> [Loan Record Created]
     │                                       │
     │                                       ▼
     └──> [Oracle Price Feed]           [Loan Active]
                                               │
                                               ▼
                                   [Loan Repayment or Liquidation]
                                               │
                                               ▼
                                      [Collateral Released]
```

---

## **Error Handling**

The protocol implements standardized error codes to improve traceability and debugging:

| Error Code | Meaning                     |
| ---------- | --------------------------- |
| `u100`     | Not authorized              |
| `u101`     | Insufficient collateral     |
| `u102`     | Below minimum collateral    |
| `u103`     | Invalid amount              |
| `u104`     | Already initialized         |
| `u105`     | Not initialized             |
| `u106`     | Invalid liquidation attempt |
| `u107`     | Loan not found              |
| `u108`     | Loan not active             |
| `u109`     | Invalid loan ID             |
| `u110`     | Invalid price               |
| `u111`     | Invalid asset type          |

---

## **Security Considerations**

* **Bitcoin Settlement:** All Stacks state transitions are anchored to Bitcoin blocks.
* **Owner-Restricted Functions:** Administrative updates restricted to `CONTRACT-OWNER`.
* **Collateral Integrity:** Loans are only issued when collateral ratios meet strict requirements.
* **Oracle Validation:** Asset prices must pass validity checks before being committed on-chain.

---

## **Future Extensions**

* 🔁 **Automated Liquidation Module** — Incentivized liquidation bots.
* 🧮 **Dynamic Interest Rates** — Algorithmic adjustments based on loan utilization.
* 💱 **Multi-Asset Collateral Support** — Beyond BTC and STX.
* 🧩 **Integration with sBTC / Native BTC Bridges** — Direct Bitcoin locking.
