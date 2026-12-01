BeatSplit

Collaborative Creator & Royalty Splits
Blockchain Technology for Business (MG3012) · BSFT, Semester 7

BeatSplit is a fully implemented, deployed and operational decentralized application (dApp) designed to facilitate transparent royalty distribution among collaborative creators. Built on the Ethereum Sepolia test network, the platform enables creators to register original works, establish contributor royalty percentages, sell licenses, simulate paid streams, and distribute payments automatically through smart contracts.

The project has been successfully developed, tested, deployed, verified and executed. All core features are functional, and the frontend is integrated with the deployed smart contracts through MetaMask.

Project Overview

BeatSplit provides an automated blockchain-based royalty distribution system for musicians, producers, designers, writers and other collaborative creators.

For example, a musician and producer release Midnight Signal with a 60% / 40% revenue split. A listener purchases a 10 BEAT license. The transaction automatically distributes 6 BEAT to the musician and 4 BEAT to the producer while recording the license purchase on-chain. Subsequently, four paid plays at 0.5 BEAT each distribute an additional 1.2 BEAT and 0.8 BEAT to the respective contributors.

The same system supports the registration and monetization of other creative works, including designs and written content.

System Architecture

The BeatSplit platform consists of the following components:

1. BeatCoin (BEAT): An 18-decimal ERC-20 token used as the platform's payment currency, featuring a faucet that allows each wallet to claim 100 BEAT every 24 hours.
2. RoyaltySplit: A smart contract that manages work registration, contributor percentages, licensing, streaming payments, play counts and lifetime earnings.
3. Payment Authorization: Buyers approve the exact BEAT amount required for licensing or simulated streaming before executing transactions.
4. Automated Settlement: Payments are distributed directly to contributors according to their predefined shares, with transaction atomicity ensuring that failed payments revert the complete transaction.
5. Frontend Studio: A responsive web interface built using HTML, CSS and JavaScript, integrated with ethers.js v6 and MetaMask for blockchain interaction.

Smart Contract Implementation

BeatCoin (BEAT)

BeatCoin is the ERC-20 payment token used throughout the BeatSplit ecosystem.

- Implements ERC-20 token standards.
- Uses 18 decimal places.
- Provides a faucet mechanism through the "claim()" function.
- Allows each wallet to claim 100 BEAT once every 24 hours.
- Supports token approvals and transfers required for royalty settlements.

RoyaltySplit

RoyaltySplit manages creative works and the associated royalty distribution mechanisms.

The contract implements seven public-facing functions and one private settlement helper, alongside its constructor, modifiers and automatically generated getters.

Function| Description
"registerWork(title, people, shares, licensePrice, streamPrice)"| Registers a creative work with 1–10 unique contributor wallets, including the lead, and validates that contributor shares total 10,000 basis points.
"buyLicense(id)"| Allows a buyer to purchase a permanent demonstration license for a registered work.
"streamWork(id, plays)"| Processes paid streaming simulations for one or more plays at the current unit price.
"updatePrices(id, licensePrice, streamPrice)"| Enables the work's lead to update licensing and streaming prices.
"setActive(id, active)"| Enables the lead to pause or resume payment activity for a work.
"getWork(id)"| Retrieves the title, lead address, prices and active status of a work.
"getContributors(id)"| Retrieves contributor addresses and their royalty percentages.
"_pay(id, amount)"| Private settlement helper responsible for distributing BEAT payments among contributors.

The contracts also provide public getters for "beat", "workCount", "totalEarned", "totalPlays" and "hasLicense".

Security and Settlement

The payment functionality incorporates:

- OpenZeppelin "ReentrancyGuard" protection for payment entry points.
- OpenZeppelin "SafeERC20" for secure token transfers.
- Atomic settlement, ensuring that payment failures revert the complete transaction.
- Fixed deployment token configuration.
- Rounded contributor calculations, with the lead receiving residual units to ensure complete distribution.
- Permanent on-chain license records.
- Transaction event logging for payment and management activity.

The following events are implemented:

- "WorkRegistered"
- "RoyaltyPaid"
- "LicensePurchased"
- "StreamPaid"

Additional events are emitted when the lead updates prices or work availability.

Work IDs begin at 1.

Development Environment

The project was developed using the following technologies and tools:

- Node.js 22.x
- Hardhat 2
- Solidity 0.8.24
- OpenZeppelin Contracts 5.0.2
- ethers.js 6.15.0
- MetaMask
- Ethereum Sepolia
- Visual Studio Code
- Git and GitHub
- HTML, CSS and JavaScript

The project uses a pinned CommonJS Hardhat toolchain, local Solidity compilation and a reproducible testing environment.

Development, Compilation and Testing

BeatSplit was successfully installed, compiled and tested using the Hardhat development environment.

The project dependencies were installed, both smart contracts were compiled successfully, and the automated test suite was executed against a local in-memory blockchain.

The automated test suite completed successfully with 8 passing tests, validating the core smart contract functionality and transaction behaviour.

The test environment operates independently of a funded wallet, external RPC credentials or API keys.

Blockchain Deployment

Both smart contracts were successfully deployed to the Ethereum Sepolia test network.

Deployment configuration

- Network: Ethereum Sepolia
- Chain ID: 11155111
- Token: BeatCoin (BEAT)
- Royalty Contract: RoyaltySplit
- Wallet Integration: MetaMask

BeatCoin was deployed first, followed by RoyaltySplit using the deployed BeatCoin contract address as its constructor parameter.

Both deployed smart contracts were successfully verified on Sepolia Etherscan using the corresponding compiler settings, source code and deployment configuration.

The deployed contracts are accessible through their respective verified contract pages on the Sepolia blockchain explorer.

Frontend Integration

The BeatSplit frontend was successfully integrated with the deployed smart contracts.

The interface uses ethers.js v6 to interact with the blockchain and MetaMask to connect user wallets, authorize transactions and execute payments.

The frontend includes:

- Wallet connection functionality.
- Network detection and Sepolia network handling.
- Smart contract address integration.
- Contract code validation.
- Token and RoyaltySplit contract compatibility checks.
- Work registration interface.
- Contributor management and percentage allocation.
- License purchase functionality.
- Simulated streaming payment functionality.
- BEAT faucet claiming.
- Work price management.
- Work activation and deactivation.
- Royalty and earnings display.
- Transaction history and receipt display.
- Studio refresh functionality.
- Wallet and network change handling.

The frontend also includes CSS-based visual components, including the spinning record, equalizer animation and contributor split bars.

No external image files or frontend build system are required.

Functional Demonstration

1. Wallet Connection

Users connect their MetaMask wallet to the BeatSplit studio. The application detects the connected wallet and verifies the network and deployed smart contracts.

2. Work Registration

The lead registers a creative work by providing:

- Work title.
- Contributor wallet addresses.
- Contributor percentage allocations.
- License price.
- Streaming price.

For the demonstration, Midnight Signal was registered with a 60% royalty share for the lead and 40% for the producer.

The contract validates contributor addresses, percentage allocations, the number of contributors and the registration parameters.

3. BEAT Faucet

Users can claim 100 BEAT through the faucet mechanism, subject to the 24-hour wallet cooldown.

The claimed tokens are used to demonstrate licensing and streaming transactions.

4. License Purchase

A listener approves the required BEAT amount and purchases a license for a registered work.

The transaction automatically distributes the payment to the registered contributors according to their royalty percentages and records the license purchase on the blockchain.

5. Simulated Streaming

Listeners can execute paid streaming simulations by specifying the number of plays.

The smart contract calculates the total payment and distributes royalties proportionally among the contributors.

6. Work Management

The lead can update the licensing price, streaming price and availability status of registered works.

Changes affect future transactions while previously recorded licenses remain valid.

7. Earnings Dashboard

Contributor wallets can reconnect to the studio and view their accumulated lifetime earnings and work-related activity.

The studio refreshes blockchain data to reflect activity from other wallets.

8. Transaction History

Confirmed transactions and receipts are displayed within the studio interface. Transaction records are permanently retained on the blockchain, even when temporary frontend receipt data is cleared after account or network changes.

GitHub Hosting and Deployment

The BeatSplit project was successfully published through GitHub and hosted using GitHub Pages.

The repository contains the smart contracts, frontend, scripts, tests, configuration files, project documentation and supporting evidence.

The frontend is accessible through the hosted GitHub Pages URL, with the deployed Sepolia contract addresses integrated into the application.

The hosted version was tested using MetaMask and the Ethereum Sepolia network.

Project Evidence

The project includes supporting evidence of implementation and execution, including:

- Successful compilation.
- Automated test results.
- Smart contract deployment records.
- Verified Sepolia contracts.
- Work registration transactions.
- License purchase transactions.
- Simulated streaming transactions.
- BEAT faucet activity.
- Frontend functionality.
- Wallet connection and payment interaction.
- Hosted application accessibility.

Screenshots, transaction receipts, explorer links and demonstration evidence document the successful execution of the project.

Final Project Status

BeatSplit has been successfully completed and implemented as a functional blockchain-based royalty distribution dApp.

The smart contracts have been developed, compiled, tested, deployed and verified on Ethereum Sepolia. The frontend has been integrated with MetaMask and the deployed contracts, and all major platform features have been successfully executed.

The project demonstrates the practical application of blockchain technology to collaborative creative ownership, transparent royalty allocation, digital licensing, simulated streaming payments and automated settlement.

The complete project is ready for demonstration and academic submission.

Scope and Limitations

BeatSplit is an academic prototype demonstrating blockchain-based royalty distribution.

- Contributor ownership is represented through fixed on-chain revenue entitlements.
- Authorship verification and contributor consent are outside the current implementation.
- Licensing represents a demonstration license recorded on-chain rather than a comprehensive legal agreement.
- Streaming is simulated through user-initiated transactions rather than integrated with external streaming platforms.
- BEAT is a test token with no redemption mechanism.
- The faucet is designed for demonstration purposes and operates using a per-wallet cooldown.
- The application loads all registered works, making it appropriate for a small demonstration catalog.

These limitations do not affect the successful execution of the core demonstration functionality.

---

BeatSplit — Collaborative Creator & Royalty Splits

Blockchain Technology for Business (MG3012) · BSFT, Semester 7