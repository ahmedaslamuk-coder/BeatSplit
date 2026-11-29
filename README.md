# BeatSplit

**Collaborative Creator & Royalty Splits** · Blockchain Technology for Business (MG3012) · BSFT, semester 5

A musician and producer release *Midnight Signal* with a 60% / 40% split. A listener buys a 10 BEAT license. In the same Sepolia transaction, the musician receives 6 BEAT, the producer receives 4 BEAT, and the buyer receives an on-chain license record. Four paid plays at 0.5 BEAT each then add 1.2 and 0.8 BEAT to their earnings. The same contract can register a design or a written work.

## Architecture in five lines

1. **BeatCoin** is the 18-decimal ERC-20 currency. Its faucet mints 100 BEAT per wallet every 24 hours.
2. **RoyaltySplit** keeps a registry of works, fixed contributor percentages, prices, licenses, play counts and lifetime earnings.
3. **The buyer** approves an exact BEAT amount, then confirms the license purchase or a batch of simulated plays.
4. **Settlement** transfers directly from the payer to each contributor. One failed transfer reverts the entire payment and all its records.
5. **The studio** reads the contracts through ethers v6 and MetaMask. Its spinning record, equalizer and split bars use CSS. No frontend build or external image files are required.

## Contract functions

RoyaltySplit has **8 custom functions**: 7 public-facing functions plus 1 private helper. The constructor and modifiers are separate. Solidity generates getters for `beat`, `workCount`, `totalEarned`, `totalPlays` and `hasLicense`. BeatCoin has one custom function, `claim()`, in addition to its inherited ERC-20 operations.

| RoyaltySplit function | Caller and result |
| --- | --- |
| `registerWork(title, people, shares, licensePrice, streamPrice)` | A lead registers 1–10 unique wallets, including their own. Positive shares must sum to 10,000 basis points. |
| `buyLicense(id)` | A buyer obtains one permanent demo license for that work. |
| `streamWork(id, plays)` | A listener pays for one or more plays at the current unit price. |
| `updatePrices(id, licensePrice, streamPrice)` | The lead sets two positive prices for future purchases and plays. |
| `setActive(id, active)` | The lead pauses or resumes new payments. |
| `getWork(id)` | Anyone can read the title, lead, two prices and active flag. |
| `getContributors(id)` | Anyone can read the credited addresses and basis points. |
| `_pay(id, amount)` | Private settlement helper shared by purchases and streams. |

Both payment entry points use OpenZeppelin ReentrancyGuard. SafeERC20 transfers the fixed deployment token. Non-lead shares round down in the smallest BEAT unit. The lead receives their share and all remaining units. The work IDs start at 1. The `WorkRegistered`, `RoyaltyPaid`, `LicensePurchased` and `StreamPaid` logs provide receipts. Lead changes to prices or availability also emit events.

## Windows setup and Sepolia deployment

Allow time for faucet eligibility, testnet confirmations and Etherscan indexing before class.

### 1. Install and test locally

Install the **Node.js 22.x Windows x64 MSI** (a recent 22.x patch), VS Code, MetaMask, and Git for Windows. Extract the ZIP into a new folder called `BeatSplit`. Open that folder in VS Code. Its root should contain `package.json`, `hardhat.config.js`, `contracts` and `frontend`. Open **Terminal → New Terminal** and select PowerShell. The `.cmd` commands below also work when PowerShell blocks unsigned npm scripts.

```powershell
node --version
npm.cmd --version
git --version
npm.cmd install
npm.cmd run compile
npm.cmd test
```

Use the pinned CommonJS Hardhat 2 toolchain in package.json. The npm install downloads OpenZeppelin 5.0.2, solc 0.8.24, ethers 6.15.0 and the plugins. Compilation uses that local solc package. After dependencies are installed, the tests run against a temporary in-memory chain without a funded wallet, RPC URL or API key. A successful run reports **8 passing**. Save a screenshot of your actual result. Keep the generated package-lock.json for your final repository.

Installers: [Node.js release downloads](https://nodejs.org/en/download) · [Git for Windows](https://git-scm.com/downloads/win) · [MetaMask](https://metamask.io/download/)

### 2. Prepare a fresh test wallet and gas

1. Make a fresh test-only wallet in MetaMask. Use separate accounts called **Lead**, **Producer** and **Listener**. Record their public addresses so they are easy to paste.
2. In MetaMask enable **Show test networks**, then select **Ethereum Sepolia**, chain ID **11155111**. Confirm the name before signing.
3. Request Sepolia ETH for Lead using a faucet listed on Ethereum.org. Use the **public address**. Send some test ETH to Listener or request it for Listener too. Lead needs gas to deploy and register. Listener needs gas to claim BEAT, approve and pay. Producer can receive and view royalties without spending gas. Faucet providers have individual eligibility rules. Try another listed faucet or ask your instructor for test ETH if necessary.
4. BEAT is the unit used for purchases. Sepolia ETH pays Ethereum transaction fees. The BeatCoin faucet becomes available in the dApp after deployment.

Faucets: [Ethereum networks and Sepolia faucets](https://ethereum.org/en/developers/docs/networks/#sepolia) · [Alchemy faucet information](https://www.alchemy.com/docs/faucets)

### 3. Configure local deployment credentials

In the Alchemy dashboard create an app, enable **Ethereum Sepolia**, and copy its HTTPS RPC endpoint. In Etherscan, create an API key in your account dashboard for source verification. In MetaMask open the fresh **Lead** account details and reveal/export that single account's private key locally. Keep the recovery phrase private. These credentials belong only in the local .env file. If you prefer wallet-signed deployment, follow the Remix route below.

```powershell
Copy-Item .env.example .env
notepad .env
```

Fill the three existing fields and save. `SEPOLIA_RPC_URL` takes the complete HTTPS endpoint. `SEPOLIA_TEST_PRIVATE_KEY` takes the fresh Lead account key with one leading `0x` and 64 hex characters after it. `ETHERSCAN_API_KEY` takes your Etherscan API key. Keep .env out of screenshots, ZIP files, Git and frontend code.

Services: [Alchemy dashboard](https://dashboard.alchemy.com/) · [Etherscan API keys](https://etherscan.io/myapikey)

### 4. Deploy, verify and connect the frontend

```powershell
npm.cmd run deploy:sepolia
```

Save the two transaction hashes and both public addresses printed in the terminal. BeatCoin deploys first. RoyaltySplit takes its address as its only constructor argument. If the first deployment confirms but the second fails, save the BeatCoin address. You can finish in the Hardhat console with `npx.cmd hardhat console --network sepolia`, then `const s = await ethers.deployContract("RoyaltySplit", ["ACTUAL_BEAT_ADDRESS"])`, `await s.waitForDeployment()`, and `await s.getAddress()`. Replace the quoted address with the saved public address.

Verify both contracts using the same source and settings. Paste actual address values into the two prompts:

```powershell
$beatAddress = Read-Host "Public BeatCoin address"
$splitAddress = Read-Host "Public RoyaltySplit address"
npx.cmd hardhat verify --network sepolia $beatAddress
npx.cmd hardhat verify --network sepolia $splitAddress $beatAddress
```

Open each address at [Sepolia Etherscan](https://sepolia.etherscan.io/) and check its **Contract** tab. If Etherscan cannot find a just-deployed contract, wait for indexing and rerun the verify command. Verification does not require another deployment.

Open **frontend/script.js**. Paste the two public addresses between the empty quotes in **BEAT_ADDRESS** and **SPLIT_ADDRESS**. Save and refresh the browser. The ABI constants are already included. The frontend checks for code at both addresses and checks which token the splitter uses.

| Deployment detail | Fill after your deployment |
| --- | --- |
| Network | Ethereum Sepolia (11155111) |
| BeatCoin / BEAT address and explorer link | Pending deployment |
| RoyaltySplit address and explorer link | Pending deployment |
| Example purchase or stream transaction link | Pending first payment |
| GitHub repository and live frontend URL | Pending publication |
| Demo recording link, if submitted | Pending recording |

Verification reference: [Hardhat 2 verification guide](https://v2.hardhat.org/hardhat-runner/docs/guides/verifying)

### Remix-only alternative for deployment

1. Open [Remix](https://remix.ethereum.org/) in the MetaMask browser. Create a blank workspace. Add the two supplied .sol files in a contracts folder.
2. In these **Remix copies only**, replace the import prefix `@openzeppelin/contracts/` with `@openzeppelin/contracts@5.0.2/` in every import. This pins the same library version as the npm project. Let Remix retrieve the imports.
3. In **Solidity Compiler**, select **0.8.24**. Under Advanced Configurations use **compiler configuration** and set the JSON below. Select the config file if prompted, then compile BeatCoin.sol and RoyaltySplit.sol.

   ```json
   {"language":"Solidity","settings":{"optimizer":{"enabled":true,"runs":200},"viaIR":true,"evmVersion":"paris","outputSelection":{"*":{"*":["abi","metadata","evm.bytecode","evm.deployedBytecode","evm.methodIdentifiers"],"":["ast"]}}}}
   ```
4. In **Deploy & Run**, select the browser extension/Injected Provider for MetaMask, connect the funded Lead account, inspect the selected address and confirm chain **11155111**. Leave transaction value at 0 ETH.
5. Enable **Contract Verification** in Plugin Manager. In its Settings choose Sepolia and enter your Etherscan API key. Enable **Verify Contract on Explorers** in Deploy & Run.
6. Select **BeatCoin** from the contract dropdown, click **Deploy**, sign and wait for its address. Select **RoyaltySplit**, paste the BeatCoin address into the constructor's **token** field, deploy and sign.
7. In the verification plugin inspect **Receipts**. If needed, verify each address manually using the same compiled workspace, network, source and settings. Keep the pinned Remix imports intact for this verification.
8. Paste the two public addresses into frontend/script.js and complete the deployment table above. The Hardhat test suite remains available separately for automated, repeatable local tests.

Remix references: [Deployment environments](https://remix-ide.readthedocs.io/en/latest/run.html) · [Contract verification](https://remix-ide.readthedocs.io/en/latest/contract_verification.html)

## Run the studio

**VS Code Live Server:** install the Live Server extension, right-click frontend/index.html and choose **Open with Live Server**. Open the shown localhost URL in the browser that has MetaMask installed. Click **Connect wallet** and approve the network switch if prompted. A direct double-click also renders index.html. If the extension does not inject into file URLs, use Live Server. The CDN, Sepolia RPC and explorer require internet access.

**Register:** connect Lead. Enter *Midnight Signal*, license **10**, stream **0.5**. Set Lead to **60**, click **+ Contributor**, paste Producer and enter **40**. Click **Register work** and confirm. Once confirmed, the card shows both credits and prices. Under **Manage work**, Lead can change prices or pause/resume the work.

**Buy or stream:** switch MetaMask to Listener, reconnect and click **Claim free BEAT**. Click **Buy license**. Confirm the exact allowance in MetaMask and then confirm the purchase. For streams enter a positive play count and click **Simulate stream**. A matching existing allowance skips the approval step. A rejected payment can leave an unused approval. Check **Transaction history** for confirmed receipts. Switch to Lead or Producer and reconnect to view that wallet’s lifetime earnings. Click **Refresh studio** to see activity from another wallet. Changing account or network reloads the session and clears its temporary receipt list. The chain retains the records.

## Host with GitHub Pages

Create an **empty public repository** named BeatSplit on GitHub. Install Git for Windows and sign in when prompted. Run from the project root **after** adding your public contract addresses, updating the deployment table and adding your screenshots:

```powershell
git init
git branch -M main
git check-ignore .env
git add .
git status --short
git commit -m "Add BeatSplit creator royalty dApp"
$repoUrl = Read-Host "Paste your GitHub repository HTTPS URL"
git remote add origin $repoUrl
git push -u origin main
```

The ignore check should print .env. Review the staged file list before the commit. In the repository, select **Settings → Pages → Deploy from a branch → main → /(root) → Save**. Wait for deployment. Open the Pages URL GitHub displays and append **/frontend/** once (for example, `https://YOUR-USERNAME.github.io/BeatSplit/frontend/`). Share this full URL with the instructor. Check it in a fresh tab using a wallet with Sepolia test ETH. Use `git add`, `git commit` and `git push` again for later edits.

Hosting reference: [GitHub Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Evidence, demo and submission

Use **screenshots/CAPTURE.md** for the exact shots and **DEMO.md** for a timed 2½-minute script and preflight checks. Take all evidence from your own test run and actual Sepolia deployment.

### Final submission checklist

- [ ] npm test passes; capture the result.
- [ ] Record both Sepolia addresses and verified explorer links above. Complete one real Sepolia purchase and stream and save the receipt URLs.
- [ ] Confirm both public addresses are in frontend/script.js. Open the hosted /frontend/ link and exercise the faucet and payment flow.
- [ ] Include contracts/, frontend/, scripts/, test/, screenshots/, hardhat.config.js, package.json, package-lock.json (after installation), .env.example, .gitignore, README.md and DEMO.md.
- [ ] Add screenshots or the required demo video link, the GitHub repository link and the live URL.
- [ ] Rebuild the ZIP **after** adding your evidence and deployed addresses. Run the following in the project root. Inspect the archive, then upload it and the required links to Google Classroom and confirm submission.

```powershell
$files = @("contracts","frontend","scripts","test","screenshots","hardhat.config.js","package.json",".env.example",".gitignore","README.md","DEMO.md")
if (Test-Path package-lock.json) { $files += "package-lock.json" }
Compress-Archive -Path $files -DestinationPath ../BeatSplit-final.zip -Force
tar -tf ../BeatSplit-final.zip
```

## Scope and limitations

- Co-ownership in this prototype means a fixed on-chain entitlement to revenue. The registration stores wallet addresses and percentages. Authorship verification, contributor consent, legal license terms and delivery of media would need separate workflows.
- The listener initiates a simulated play. External streaming platforms would need a trusted, funded reporting integration. The contract pays only when someone sends a transaction and that transaction confirms. Existing licenses survive price changes and pauses.
- A wallet can license each work once and can purchase repeat streams. A contributor can also pay. Its dashboard reports gross royalties, including its own share of any self-payment.
- Work titles are public. The frontend trims whitespace and permits 1–96 UTF-8 bytes. Percentages allow two decimal places. BEAT amounts allow 18. Displayed prices are checked before submission; the exact approval caps spending if a price rises before confirmation.
- The faucet is for demonstrations, with a per-wallet cooldown. Anyone can create a new wallet. BEAT has no redemption mechanism. The marketplace loads every work, which is suitable for a small course demo; a larger catalog would need pagination or an indexer.
