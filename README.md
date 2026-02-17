PortfolioSentinel: Autonomous Rebalancing Protocol
==================================================

I. Executive Overview
---------------------

I have engineered **PortfolioSentinel**, a sophisticated, agent-driven smart contract for the Stacks blockchain. This protocol is designed to automate the heavy lifting of portfolio management by maintaining specific asset weight distributions through a decentralized "Keeper" architecture. In an environment where market volatility can skew a balanced portfolio in minutes, I designed this contract to act as an autonomous stabilizer, ensuring that long-term investment strategies are adhered to without the need for constant manual oversight.

PortfolioSentinel functions as a programmable fund manager. By defining target weights and whitelisting specific SIP-010 compatible assets (or mock equivalents), the owner delegates the operational execution to a Keeper---an automated bot or authorized entity---that triggers the rebalancing logic whenever the temporal and mathematical conditions are met.

* * * * *

II. System Architecture & Technical Specifications
--------------------------------------------------

### Core Design Philosophy

I built this contract on the principles of **Security-First Automation**. Every state transition is guarded by multi-layered assertions, and the rebalancing logic is decoupled from the administrative logic to prevent unauthorized parameter manipulation during execution.

### Mathematical Framework

To ensure precision in a decimal-less environment like Clarity, I utilize a fixed-point arithmetic system:

-   **Weight Scale ($W$):** Defined at $10^4$ (10,000 basis points).

-   **Precision:** Allows for granularity down to $0.01\%$.

-   **Rebalance Condition:** The agent evaluates the current height $H_c$ against the last recorded height $H_l$:

    $$H_c - H_l \ge 144$$

* * * * *

III. Detailed Functional Documentation
--------------------------------------

### 1\. Private Functions (Internal Logic)

I have encapsulated the core computational logic within private functions to minimize the attack surface and ensure that sensitive calculations cannot be triggered out of context.

-   **`is-valid-asset`**: Validates whether a principal has been whitelisted and enabled. It prevents the agent from attempting to rebalance "dust" or malicious tokens.

-   **`get-oracle-price`**: A placeholder for a decentralized oracle. It currently pulls from a `mock-prices` map, allowing for predictable testing of the rebalancing triggers.

-   **`calc-current-weight`**: Performs the critical ratio calculation:

    $$\text{Weight} = \frac{\text{Asset Value} \times 10000}{\text{Total Portfolio Value}}$$

-   **`check-and-rebalance`**: The primary iterator function used within the `fold` operation. It assesses whether an asset's current weight deviates from the target and simulates the swap logic.

### 2\. Public Functions (State Mutation)

These functions are the primary entry points for interacting with the contract. I have categorized them by permission level.

#### Administrative (Owner Only)

-   **`propose-owner` / `claim-ownership`**: Implements a robust two-step transfer pattern. This prevents the "dead-end" scenario where ownership is accidentally sent to an incorrect or burner address.

-   **`set-keeper`**: Assigns the principal authorized to call the `execute-rebalance` function.

-   **`add-asset` / `disable-asset`**: Manages the lifecycle of supported tokens within the fund.

-   **`set-target-weight`**: Updates the desired allocation for a specific asset (e.g., setting STX to 5000 bps).

-   **`set-paused`**: A circuit breaker that halts all rebalancing operations in the event of a black swan market event.

#### Operational (Keeper Only)

-   **`execute-rebalance`**: The heart of the agent. It accepts a `list` of assets and performs a batch rebalance. I have included extensive `print` events here to ensure that every action taken by the agent is indexed by off-chain explorers for full transparency.

### 3\. Read-Only Functions (Data Retrieval)

I provide these for seamless integration with frontend dashboards and off-chain monitoring tools.

-   **`get-owner`**: Returns the current administrative principal.

-   **`get-keeper`**: Returns the authorized execution agent.

-   **`is-paused`**: Returns the current operational status of the contract.

-   **`get-asset-data`**: (Implicit through map access) Provides the decimals and symbols for UI rendering.

* * * * *

IV. Security & Guardrails
-------------------------

I have integrated several industry-standard safety mechanisms to ensure the integrity of the portfolio:

-   **Cooldown Enforcement**: The `rebalance-interval` of 144 blocks ensures that the keeper cannot "churn" the portfolio, which would result in excessive transaction fees and slippage loss.

-   **Slippage Bounds**: The `max-slippage-bps` variable (defaulting to 500 bps or 5%) ensures that the agent will not execute swaps during periods of extremely low liquidity.

-   **Clarity 2.0 Compliance**: The contract utilizes modern Clarity syntax, ensuring optimized gas costs and predictable execution paths.

* * * * *

V. Contribution Guidelines
--------------------------

I am committed to making PortfolioSentinel the standard for autonomous management on Stacks. I welcome pull requests that focus on:

1.  **Integration of Redstone/Pyth Oracles**: Replacing mock price logic with live feeds.

2.  **AMM Integration**: Connecting the `check-and-rebalance` logic to Alex or Velar swap pools.

3.  **Advanced Strategies**: Adding support for "Trailing Stop" rebalancing or "Volatility-Based" intervals.

* * * * *

VI. License
-----------

### MIT License

Copyright (c) 2026 PortfolioSentinel Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

* * * * *

