# 🟠 **SatoshiCore – Bitcoin-Native Liquidity Engine**

### *Transforming Idle Bitcoin into Productive Capital*

---

## 📖 Overview

**SatoshiCore** is a **Bitcoin-native DeFi lending protocol** built exclusively on the **Stacks** blockchain.
It enables Bitcoin holders to **unlock liquidity without selling** their BTC holdings, by collateralizing them into a **trustless over-collateralized lending system** powered by **Clarity smart contracts**.

The protocol ensures **Bitcoin-level security**, **transparent on-chain operations**, and **intelligent risk management**, bringing sustainable yield and capital efficiency to Bitcoin holders within the Stacks ecosystem.

---

## ⚙️ System Overview

At its core, **SatoshiCore** acts as a **non-custodial liquidity engine** that bridges Bitcoin and DeFi. Users deposit BTC (represented as **sBTC**), use it as collateral, and borrow USD-pegged stablecoins against it.

The system automatically maintains safe collateral ratios, applies interest accrual, and allows for liquidation of under-collateralized positions to protect lender capital.

### Core Functional Flow

1. **Deposit Collateral:**
   Users deposit Bitcoin (in sBTC form) to open a position.
2. **Borrow Stablecoins:**
   Borrow up to a **70% Loan-to-Value (LTV)** ratio based on live BTC/USD oracle pricing.
3. **Accrue Interest:**
   Debt grows at a **base 5% APR**, adjusted algorithmically per block.
4. **Repay Debt:**
   Borrowers can repay partially or fully at any time to restore liquidity.
5. **Withdraw Collateral:**
   Once debt is cleared (or safely collateralized), collateral can be withdrawn.
6. **Liquidation:**
   If a borrower’s collateralization falls below **125%**, liquidators can repay the borrower’s debt and seize BTC with a **10% liquidation bonus**.

---

## 🏗️ Contract Architecture

| **Module**                  | **Description**                                                                                    |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| **Core Protocol Constants** | Defines fixed parameters such as collateralization ratios, APR, thresholds, and precision factors. |
| **Error Codes**             | Unified set of error constants for robust error handling and contract safety.                      |
| **State Variables**         | Tracks global and per-user states for collateral, debt, prices, and accruals.                      |
| **Oracle Integration**      | Owner-managed BTC/USD oracle updates with anti-manipulation checks (max 20% deviation).            |
| **Collateral Management**   | Functions for depositing, withdrawing, and tracking user Bitcoin collateral.                       |
| **Debt Management**         | Logic for borrowing, interest accrual, repayment, and liquidation enforcement.                     |
| **Global Maintenance**      | Periodic global interest accrual via the `process-global-interest-accrual` function.               |

---

## 🔐 Key Protocol Features

### 🧱 **Bitcoin-First Architecture**

* Native **sBTC integration** ensures all assets inherit **Bitcoin security**.
* Built entirely in **Clarity**, ensuring deterministic execution and full on-chain transparency.

### ⚖️ **Dynamic Risk Management**

* **125% minimum collateralization** enforced.
* **Automatic liquidation engine** prevents bad debt.
* **Real-time price feeds** with deviation limits protect against oracle manipulation.

### 📈 **Yield Optimization**

* **5% base APR**, compounding per block.
* Interest accrues globally and per user to maintain system balance.
* Algorithmically scalable parameters for future rate adjustments.

### 🔎 **Full Transparency**

* **All positions** are visible and verifiable on-chain.
* No off-chain accounting, hidden custodians, or external intermediaries.

---

## 📊 Data Structures

### **Global State Variables**

| Variable                     | Type   | Description                                     |
| ---------------------------- | ------ | ----------------------------------------------- |
| `protocol-initialized`       | `bool` | Indicates if the protocol is active.            |
| `total-collateral-deposited` | `uint` | Tracks global sBTC collateral.                  |
| `total-outstanding-debt`     | `uint` | Tracks total system debt.                       |
| `current-btc-price-usd`      | `uint` | Current BTC/USD price (oracle feed).            |
| `previous-btc-price-usd`     | `uint` | Previous BTC/USD price (for deviation control). |

### **User-Specific Mappings**

| Map                       | Key         | Value  | Description                                  |
| ------------------------- | ----------- | ------ | -------------------------------------------- |
| `user-collateral-balance` | `principal` | `uint` | User’s collateral amount (in satoshis).      |
| `user-debt-balance`       | `principal` | `uint` | User’s outstanding debt (in USD stablecoin). |
| `user-last-accrual-block` | `principal` | `uint` | Last block when interest was calculated.     |

---

## 🔄 Contract Data Flow

```mermaid
flowchart TD
    A[Deposit Collateral] --> B[Borrow Stablecoin]
    B --> C[Accrue Interest Over Time]
    C --> D[Health Factor Calculation]
    D -->|Healthy| E[Optional: Withdraw Collateral]
    D -->|Below Threshold| F[Liquidation Trigger]
    F --> G[Liquidator Seizes Collateral + Penalty]
    E --> H[Debt Repaid / Position Closed]
    G --> H
```

---

## 🧮 Risk Parameters

| Parameter                   | Symbol                  | Value | Description                                 |
| --------------------------- | ----------------------- | ----- | ------------------------------------------- |
| **Collateralization Ratio** | –                       | 125%  | Required to maintain safety margin.         |
| **Max LTV**                 | `MAX-LTV-RATIO`         | 70%   | Borrow limit relative to collateral value.  |
| **Liquidation Threshold**   | `LIQUIDATION-THRESHOLD` | 80%   | Trigger for liquidation eligibility.        |
| **Liquidation Penalty**     | `LIQUIDATION-PENALTY`   | 10%   | Bonus to incentivize liquidators.           |
| **Base APR**                | `BASE-APR`              | 5%    | Annual interest rate on borrowed positions. |
| **Max Price Deviation**     | `MAX-PRICE-DEVIATION`   | 20%   | Oracle safeguard threshold.                 |

---

## 🚀 Deployment & Initialization

### 1️⃣ **Deploy Contract**

Deploy the Clarity contract to the Stacks network using your preferred method (e.g. Clarinet or Stacks CLI).

### 2️⃣ **Initialize Protocol**

```clarity
(initialize-protocol u65000) ;; e.g. initial BTC/USD price = $65,000
```

* Must be executed **once** by the **contract owner**.
* Sets up the oracle and protocol baseline.

### 3️⃣ **Update Oracle Price**

```clarity
(update-btc-price u67000)
```

* Restricted to **contract owner** or trusted oracle operator.
* Validates price deviation before updating.

---

## 🧰 Core Public Functions

| Function                                         | Description                                           |
| ------------------------------------------------ | ----------------------------------------------------- |
| `(deposit-collateral amount)`                    | Deposit BTC collateral into the system.               |
| `(withdraw-collateral amount)`                   | Withdraw available collateral (post debt check).      |
| `(borrow-against-collateral amount)`             | Borrow stablecoins against your collateral.           |
| `(repay-debt amount)`                            | Repay debt (partial or full).                         |
| `(liquidate-position borrower repayment-amount)` | Liquidate undercollateralized borrower and seize BTC. |
| `(process-global-interest-accrual)`              | Apply global interest updates on all positions.       |

---

## 🧠 Security Considerations

* **Owner-Restricted Oracle Updates:** Prevents untrusted price manipulation.
* **Collateral & Arithmetic Validation:** All arithmetic operations include overflow checks.
* **Immutable Constants:** Risk parameters are hardcoded for predictability.
* **Non-Custodial Design:** All state transitions are on-chain; no admin can access user funds.

---

## 📜 License

**SatoshiCore** is released under the **MIT License**.
Open to audit, extend, and integrate within the **Stacks DeFi ecosystem**.

---

## 🧩 Future Enhancements

* Integration with decentralized BTC oracles (e.g., **ALEX**, **Zest**, **sBTC Feed**)
* Dynamic interest rate curves (supply/demand-based)
* Collateral diversification (support for multiple BTC-pegged assets)
* Protocol revenue sharing for sBTC liquidity providers

