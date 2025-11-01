# Parity Wallet Attacks: Two Catastrophic Exploits

**First Attack - July 19, 2017**  
**Funds Stolen:** 153,000 ETH (~$30M USD at the time)  
**Vulnerability:** Delegatecall with uninitialized library  

**Second Attack - November 6, 2017**  
**Funds Locked:** 513,774 ETH (~$150M USD at the time)  
**Vulnerability:** Accidental library destruction via selfdestruct  
**Status:** Funds remain locked forever

---

##  Table of Contents

1. [Executive Summary](#executive-summary)
2. [What Was Parity Wallet?](#what-was-parity-wallet)
3. [First Attack: The Multi-Sig Hack](#first-attack-the-multi-sig-hack)
4. [Second Attack: The Library Destruction](#second-attack-the-library-destruction)
5. [Remediation](#remediation-prevention-strategies)

---

##  Executive Summary

The Parity Wallet suffered two devastating attacks in 2017, both stemming from vulnerabilities in its multi-signature wallet implementation and library pattern usage.

**First Attack (July 2017):**
An attacker exploited an uninitialized library contract to take ownership of multiple Parity multi-sig wallets, stealing 153,000 ETH. The vulnerability allowed anyone to call the initialization function and become the owner of the library contract, which wallet contracts relied on via delegatecall.

**Second Attack (November 2017):**
A user (going by "devops199") accidentally triggered the library's `kill()` function, destroying the library contract that over 500 wallets depended on. This permanently locked 513,774 ETH across multiple wallets, with no way to recover the funds.

**Key Insights:**
- Demonstrates dangers of delegatecall with external libraries
- Shows how a single library bug can affect hundreds of dependent contracts
- Highlighted the importance of library initialization and access control

---

##  What Was Parity Wallet?

### Overview

Parity Wallet was a popular Ethereum multi-signature wallet implementation developed by Parity Technologies. 

### Multi-Signature Concept

**How Multi-Sig Works:**
- Requires multiple signatures (M-of-N) to execute transactions
- Example: 2-of-3 wallet needs 2 out of 3 owners to approve
- Provides enhanced security vs single-key wallets
- Common for corporate treasuries and high-value holdings


### Architecture

**Key Design Decisions:**
1. **Library Pattern:** One library contract, many wallet contracts
2. **Delegatecall:** Wallets delegatecall to library for all logic
3. **Gas Optimization:** Reduces deployment costs (deploy library once)
4. **Upgradability:** Change library address to upgrade functionality

**The Problem:**
This architecture created a single point of failure. If the library was compromised or destroyed, ALL wallets depending on it would be affected.

---

##  First Attack: The Multi-Sig Hack

### Timeline

**July 19, 2017:**
- **Discovery:** Community member notices unusual transactions
- **Attacker Address:** 0xb3764761e297d6f121e79c32a65829cd1ddb4d32
- **Total Stolen:** 153,000 ETH (~$30M USD)

### The Vulnerability

**Root Cause:** The WalletLibrary contract had a public initialization function that was never called after deployment. Anyone could call it and become the owner.

### Attack Mechanism

**Step-by-Step Attack:**
```
1. Attacker discovers WalletLibrary is uninitialized
   ↓
2. Attacker calls WalletLibrary.initWallet(attackerAddress, 1, 0)
   → Makes attacker the owner of the LIBRARY itself
   ↓
3. Now attacker controls the library
   → Any wallet using this library is compromised
   ↓
4. Attacker identifies wallets using vulnerable library
   → Scans blockchain for wallet contracts
   ↓
5. For each wallet:
   → Wallet.delegatecall to execute(attackerAddress, walletBalance, "")
   → Wallet executes in its own context
   → But uses attacker-controlled library logic
   ↓
6. Funds transferred to attacker's address
```

**The Fix:**
```solidity
contract WalletLibrary {
    bool public initialized;
    
    function initWallet(address[] _owners, uint _required) public {
        // Add initialization check!
        require(!initialized, "Already initialized");
        initialized = true;
        owners = _owners;
        required = _required;
    }
}
```

---

##  Second Attack: The Library Destruction

### Timeline

**November 6, 2017:**
- **User:** "devops199" (GitHub username)
- **Action:** Accidentally called `kill()` function on WalletLibrary
- **Result:** Library contract selfdestructed
- **Impact:** 513,774 ETH locked forever across 587 wallets

### The Vulnerability

**Root Cause:** After the July fix, Parity deployed a new WalletLibrary but made the same mistake: they didn't initialize it! Additionally, the library had a `kill()` function (selfdestruct) that wasn't properly protected.

### What Happened

**The Accident:**

A GitHub user "devops199" was apparently exploring the Parity contracts and made two calls:
```javascript
// First transaction: Initialize library (made themselves owner)
WalletLibrary.initWallet([devops199Address], 1, 0);

// Second transaction: Called kill
WalletLibrary.kill(devops199Address);
```

**devops199's GitHub Comment:**
> "I accidentally killed it."

**What They Thought:**
- Likely experimenting with contract
- Didn't understand they were calling the actual library
- Thought they were testing on a personal instance

**What Actually Happened:**
```
1. devops199 calls initWallet on WalletLibrary
   → Becomes owner of the library
   
2. devops199 calls kill(devops199Address)
   → selfdestruct executes
   → Library contract code deleted from blockchain
   → Library address now empty (no code)
   
3. All wallet contracts still reference library address
   → But library doesn't exist anymore
   → Wallets can't execute ANY functions
   → All delegatecalls fail
   → Funds permanently locked
```
---

### Why The Library Itself Could Be Initialized

**The Confusion:**
```
WalletLibrary is BOTH:
1. A library (provides code for wallets)
2. A contract (has its own storage)

Because it's a contract, it can be called directly:
→ Can call initWallet on library itself
→ Can set owners in library's own storage
→ Can call kill() on library itself

This dual nature was the design flaw!
```
---

## Remediation: Prevention Strategies

Both Parity attacks stemmed from flaws in the "contract-as-library" design pattern and improper initialization handling. Modern prevention strategies focus on three key areas:

1. **Proper Initialization Management (for Upgradeable Contracts)**

* **The `constructor` Problem:** A `constructor` only runs when a contract is *created*. In a "proxy" pattern (like the Parity wallet), the *library's* `constructor` is never called within the *proxy's* storage context.
* **The Solution:** A public `initialize()` function (like Parity's `initWallet`) is used, which acts as a "constructor" for the proxy.
* **The Key Protection:** This `initialize()` function MUST be protected to be called only *once*. Today, the industry standard is to use OpenZeppelin's `Initializable` contract, which provides the `initializer` modifier:

```solidity
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";

contract MyUpgradeableContract is Initializable {
    uint public x;
    /// @custom:oz-upgrades-unsafe-allow constructor
    constructor() {
        // An empty constructor is needed
        // to disable automatic initialization
        _disableInitializers(); 
    }

    function initialize(uint _x) public initializer {
        // This code acts as the constructor
        x = _x;
    }
}
```
2. **Strict Access Control**

* **Dangerous Functions:** Functions that can destroy or alter logic (like `kill()` or `selfdestruct`) must NEVER be publicly exposed without control.
* **The Solution:** They must be protected by strict access control, typically `onlyOwner` (like OpenZeppelin's `Ownable` pattern). Parity's `kill()` function was `public` and unprotected.
3. **Using Solidity's library Keyword (When Possible)**

* **The Design Flaw:** Parity's fundamental problem was that their "library" was a full *contract* with its own state and address.
* **The Solution:** If the logic does not need its own state, it should be implemented as a true Solidity `library` (using the `library` keyword). Solidity libraries are *stateless* (they have no storage) and their functions are `internal` by default. They cannot be called directly by an external user (like "devops199" did), completely preventing the destruction attack.