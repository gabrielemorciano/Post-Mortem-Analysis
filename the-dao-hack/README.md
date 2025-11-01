# The DAO Hack

**Date:** June 17, 2016  
**Funds at Risk:** 3.6M ETH (~$50M USD at the time)  
**Vulnerability:** Reentrancy Attack  
**Impact:** Ethereum hard fork, creation of Ethereum Classic  
**Attacker:** Unknown (username: "attacker" on Etherscan)

---

##  Table of Contents

1. [Executive Summary](#executive-summary)
2. [What Was The DAO?](#what-was-the-dao)
3. [The Vulnerability](#the-vulnerability)
4. [Remediation](#remediation-how-to-prevent-the-attack)

---

##  Executive Summary

The DAO (Decentralized Autonomous Organization) hack remains the most consequential smart contract exploit in blockchain history. On June 17, 2016, an attacker exploited a reentrancy vulnerability to drain 3.6 million ETH (approximately 30% of The DAO's total funds) into a child DAO, effectively stealing $50 million USD.

The severity of the attack led to an unprecedented decision: a hard fork of the Ethereum blockchain to reverse the theft. This controversial move split the community, resulting in two separate blockchains:
- **Ethereum (ETH)**: The forked chain where the hack was reversed
- **Ethereum Classic (ETC)**: The original chain where "Code is Law" prevailed

---

##  What Was The DAO?

### Overview

The DAO was launched on April 30, 2016, as the first large-scale experiment in decentralized governance and venture capital. It was created by Slock.it, a German blockchain company, with code written by Christoph Jentzsch.

### Concept

**The Vision:**
- Decentralized Venture Capital fund run entirely by smart contracts
- Token holders vote on investment proposals
- No centralized management or board of directors
- Profits distributed proportionally to token holders

**How It Worked:**
1. Users send ETH to The DAO smart contract
2. Receive DAO tokens proportional to their investment
3. Token holders propose investment opportunities
4. Community votes on proposals (1 token = 1 vote)
5. If approved, funds are allocated from the DAO
6. Profits return to the DAO and are distributed to token holders

### The Numbers

**Crowdfunding Success (Record-Breaking):**
- **Raised:** 12.7M ETH (~$150M USD)
- **Token Holders:** ~11,000 participants
- **Duration:** 28-day crowdfunding period
- **Largest Crowdfund:** Biggest crowdfunding in history at the time

**Timeline:**
- April 30, 2016: The DAO launches
- May 28, 2016: Crowdfunding period ends
- June 9, 2016: Security researcher identifies vulnerability
- June 12, 2016: Anti-pattern discovered
- June 17, 2016: Attack begins
- June 28, 2016: Hard fork debate
- July 20, 2016: Hard fork executed

##  The Vulnerability

### Reentrancy Explained

**What is Reentrancy?**

Reentrancy occurs when a contract makes an external call to another contract before updating its own state. The called contract can then "reenter" the original contract before the first execution completes.

### The Vulnerable Code

```solidity
contract DAO {
    mapping(address => uint256) public credit;
    
    function withdraw(address account) public {
        uint amount = credit[account];
        
        // VULNERABILITY: External call BEFORE state update
        if (account.call.value(amount)()) {
            // If call succeeds, reset balance
            credit[account] = 0;
        }
    }
}
```

**Why This is Vulnerable:**
```solidity
// Step-by-step execution:

1. Attacker calls withdraw(attackerContract)
   → amount = credit[attackerContract] = 1 ETH
   
2. Contract sends 1 ETH to attackerContract
   → Triggers attackerContract's fallback function
   
3. AttackerContract's fallback:
   → Immediately calls withdraw(attackerContract) AGAIN
   
4. CRITICAL: credit[attackerContract] is STILL 1 ETH
   → Because we haven't reached the line: credit[account] = 0
   
5. Contract sends ANOTHER 1 ETH
   → Triggers fallback AGAIN
   
6. Loop continues until contract is drained
   
7. Finally, all credit[account] = 0 executions run
```

Note: The code shown is a simplified example. The actual vulnerability in The DAO contract was more complex, involving the splitDAO function which recursively called withdrawRewardFor(). However, the root cause remains the same: an external call was made before updating internal state variables, allowing a reentrancy attack. 

**Attacker's Message:**

The attacker posted an open letter (still visible on Pastebin):

> "I have carefully examined the code of The DAO and decided to participate after finding the feature where splitting is rewarded with additional ether. I have made use of this feature and  have rightfully claimed 3,641,694 ether, and would like to thank the DAO for this reward. It is my understanding that the DAO code contains this feature to promote decentralization and encourage the creation of 'child DAOs'."

**Analysis of Message:**
- Attacker claims exploit was "legal" within the code
- Invokes "Code is Law" philosophy

---

## Remediation: How to Prevent The Attack

The DAO hack highlighted a critical vulnerability that led to the development of a core smart contract security pattern: **Checks-Effects-Interactions (CEI)**.

This pattern dictates the order of operations within a function:

1. **Checks:** Perform all validation (e.g., require(msg.sender == owner), require(balance > amount)). 
2. **Effects:** Update all internal state variables (e.g., credit[account] = 0). 
3. **Interactions:** Perform all external calls (e.g., account.call.value(amount)()).

### Secure Code (Using CEI Pattern)

Here is the corrected version of the vulnerable code. By updating the user's balance to zero *before* sending the ETH, the attacker's recursive call would find credit[account] = 0 and fail.

```solidity

contract DAO {
    mapping(address => uint264) public credit;
    
    function withdraw(address account) public {
        uint amount = credit[account];
        
        // 1. CHECKS
        require(amount > 0, "No funds to withdraw");
        
        // 2. EFFECTS (State update FIRST)
        credit[account] = 0;
        
        // 3. INTERACTIONS (External call LAST)
        (bool success, ) = account.call.value(amount)("");
        require(success, "External call failed");
    }
}
```