# InnovateFund
## Blockchain Crowdfunding & Milestone Fund Management

InnovateFund is an educational prototype of a decentralized crowdfunding platform built on Ethereum. It uses a Solidity smart contract to hold contributed ETH and release campaign funds to the project owner when milestone approval conditions are met.

> **Network:** Ethereum Sepolia Testnet  
> **Status:** Academic demonstration prototype. It has not been security-audited and is not intended for real funds.

## 1. Project objectives

The project aims to improve trust in crowdfunding by:
- Keeping contributed funds in a smart contract instead of allowing the project owner to withdraw them freely.
- Allowing supporters to contribute ETH through a connected wallet.
- Tracking campaign funding progress and remaining fundraising time.
- Requiring milestone evidence and supporter voting before milestone funds are released.
- Allowing supporters to claim refunds when a campaign ends without reaching its funding goal.
- Making blockchain transactions independently verifiable.

## 2. Main features

| Feature | Smart contract function | Description |
|---|---|---|
| Create Campaign | `createCampaign()` | Creates a campaign with a funding goal, duration, and milestone allocations. |
| Contribute Funds | `contribute()` | Accepts ETH contributions while the campaign is active and below its goal. |
| Track Funding Progress | `getCampaign()` | Returns campaign details, total raised, deadline, remaining time, and milestone count. |
| Request Fund Release | `requestMilestone()` | Allows the owner to submit milestone evidence after the campaign reaches its goal. |
| Approve Milestone | `voteMilestone()` | Allows contributors to vote for or against a requested milestone. |
| Refund Contribution | `claimRefund()` | Allows a contributor to reclaim their contribution if the deadline has passed and the goal was not reached. |
| View Milestone | `getMilestone()` | Returns milestone description, proof, allocation, votes, and status. |

The frontend also provides wallet connection, campaign creation, contribution, milestone requests, voting, and refund actions.

## 3. Technology stack

- **Solidity** — smart contract language
- **Remix IDE** — contract development, compilation, and deployment
- **Ethereum Sepolia Testnet** — blockchain testing network
- **MetaMask** — wallet connection and transaction signing
- **HTML / CSS / JavaScript** — frontend
- **Ethers.js v6** — frontend-to-contract interaction

## 4. Project structure

```text
InnovateFund/
├── contracts/
│   └── InnovateFund.sol
├── frontend/
│   └── index.html
├── screenshots/
│   ├── 01_CreateCampaign.png
│   ├── 02_Contribute.png
│   ├── 03_FundingProgress.png
│   ├── 04_RequestMilestone.png
│   ├── 05_ApproveMilestone.png
│   └── 06_Transaction.png
└── README.md
```

Create these folders and add your actual files and screenshots. The screenshot names are suggestions.

## 5. Requirements

Before running the project, prepare:
1. A browser with the MetaMask extension installed.
2. A MetaMask account configured for **Ethereum Sepolia**.
3. Sepolia test ETH for transaction gas and test contributions.
4. The deployed InnovateFund contract address.
5. A local web server such as the VS Code Live Server extension.

Never use a wallet containing real funds for this classroom demonstration.

## 6. Deploy the smart contract

1. Open [Remix IDE](https://remix.ethereum.org/).
2. Create or open `InnovateFund.sol` and paste the project contract source code.
3. Select a Solidity compiler version compatible with the source pragma (for example, `0.8.20`).
4. Compile the contract and resolve any compiler errors.
5. Open **Deploy & Run Transactions**.
6. Connect MetaMask using **Injected Provider** and select **Sepolia**.
7. Select `InnovateFund` and click **Deploy**.
8. Confirm the deployment transaction in MetaMask.
9. Copy the deployed contract address for the frontend configuration.

## 7. Configure and run the frontend

1. Open `frontend/index.html` in a code editor.
2. Find the `CONTRACT_ADDRESS` constant in the JavaScript section.
3. Replace the placeholder with the deployed contract address:

```javascript
const CONTRACT_ADDRESS = "YOUR_DEPLOYED_CONTRACT_ADDRESS";
```

4. Save the file.
5. Open the `frontend` folder in VS Code and run `index.html` using Live Server (or another local HTTP server).
6. Open the local website in a browser with MetaMask installed.
7. Click **Connect Wallet** and approve the connection.
8. Confirm MetaMask is connected to Sepolia.

The frontend loads Ethers.js v6 from a CDN, so an internet connection is required.

## 8. How to use the application

### 8.1 Create a campaign

Connect the project owner's wallet and open **Create Campaign**. Enter the campaign name, description, funding goal in ETH, fundraising duration in days, milestone descriptions, and milestone allocations. The total milestone allocation must not exceed the campaign goal.

### 8.2 Contribute to a campaign

Switch to a supporter wallet, open a campaign, enter the contribution amount in ETH, and confirm the transaction in MetaMask.

### 8.3 Request a milestone release

Switch back to the campaign owner's wallet. Open the campaign and submit a URL as milestone evidence. The campaign must have reached its funding goal.

### 8.4 Vote on a milestone

Switch to a wallet that contributed to the campaign. Open the requested milestone and vote to approve or reject it. Each supporter can vote once per milestone.

In the supplied contract, approval occurs when total ETH-weighted **yes** votes become greater than 50% of the campaign's total raised amount. When this condition is met, the contract transfers the milestone's allocated ETH to the campaign owner.

### 8.5 Claim a refund

If the campaign deadline has passed and the funding goal was not reached, a contributor can use **Claim Refund** from the campaign detail view. The refund is based on that wallet's recorded contribution.

## 9. Useful contract functions

| Function | Purpose |
|---|---|
| `campaignCount()` | Returns the number of campaigns created. |
| `createCampaign(name, details, goal, duration, descriptions, amounts)` | Creates a campaign. Goal and milestone amounts use wei; duration uses seconds. |
| `contribute(campaignId)` | Receives ETH for a campaign; send ETH as the transaction value. |
| `getCampaign(campaignId)` | Reads campaign information. |
| `requestMilestone(campaignId, milestoneId, proof)` | Submits milestone evidence. |
| `voteMilestone(campaignId, milestoneId, approve)` | Casts an approval or rejection vote. |
| `claimRefund(campaignId)` | Claims a refund when the campaign failed to reach its goal. |
| `getMilestone(campaignId, milestoneId)` | Reads milestone information and voting totals. |
| `getContribution(campaignId, supporter)` | Reads a wallet's contribution. |
| `hasVoted(campaignId, milestoneId, supporter)` | Checks whether a wallet has voted. |

**Unit note:** The smart contract accepts goal and milestone allocation arguments in wei. The frontend converts ETH inputs to wei using `ethers.parseEther()`. Contributions are sent as the transaction's `value` in wei.

## 10. Testing checklist

- [ ] Connect MetaMask on Sepolia.
- [ ] Create a campaign.
- [ ] Contribute ETH from a separate supporter account.
- [ ] Confirm the raised amount and campaign progress.
- [ ] Submit milestone evidence from the owner account.
- [ ] Vote from contributor account(s).
- [ ] Verify the milestone payment after the approval threshold is reached.
- [ ] Test a failed campaign and claim a refund after its deadline.
- [ ] Check relevant transactions on Sepolia Etherscan.

For a reliable demonstration, use separate owner and supporter accounts. The supporter account needs enough Sepolia ETH for both the contribution and gas fees.

## 11. Blockchain links

Fill in these values after deployment:

- **Network:** Ethereum Sepolia
- **Contract address:** `PASTE_DEPLOYED_CONTRACT_ADDRESS_HERE`
- **Sepolia Etherscan contract page:** `https://sepolia.etherscan.io/address/PASTE_DEPLOYED_CONTRACT_ADDRESS_HERE`
- **GitHub repository:** `PASTE_GITHUB_REPOSITORY_URL_HERE`

Do not publish private keys, Secret Recovery Phrases, or wallet passwords.

## 12. Current prototype limitations and security notes

This repository is an educational prototype. It has not undergone a professional security audit and must not be used to manage real funds.

Known limitations of the supplied example:
- Milestone evidence is stored as a text URL; the file itself is not uploaded to the blockchain.
- The frontend focuses on campaign and milestone actions. A complete historical funding-transparency dashboard based on contract events may be added separately.
- The contract does not provide a general withdrawal path for campaign funds left unallocated after successful milestone payments.
- The voting rule uses contributed ETH as voting weight and compares yes votes against the campaign's total raised amount. It does not implement a separate quorum or voting deadline.
- The example should be reviewed and tested for reentrancy, edge cases, and other smart-contract risks before any real-world use.

---

**Developed as an academic blockchain project: InnovateFund — Blockchain Crowdfunding & Milestone Fund Management.**
