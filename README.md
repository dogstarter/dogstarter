<p align="center">
  <img src="banner.svg" alt="DogStarter: launch and trade meme coins on DogeOS" width="100%">
</p>

<p align="center"><a href="https://dogstarter.dog"><img src="assets/cta-app.svg" height="48" alt="Launch app"></a><a href="https://swap.dogstarter.dog"><img src="assets/cta-dogswap.svg" height="48" alt="Open DogSwap"></a></p>

<p align="center"><a href="https://x.com/dogstarterhq"><img src="assets/soc-x.svg" height="40" alt="X"></a><a href="https://t.me/dogstarter"><img src="assets/soc-telegram.svg" height="40" alt="Telegram channel"></a><a href="https://t.me/dogstarter_dog"><img src="assets/soc-chat.svg" height="40" alt="Community chat"></a><a href="mailto:contact@dogstarter.dog"><img src="assets/soc-mail.svg" height="40" alt="Email"></a></p>

<p align="center"><img src="assets/status.svg" height="30" alt="DogeOS testnet, chain ID 6281971, verified on Sourcify, automated security scans"></p>

## About DogStarter

DogStarter is a meme coin launchpad on **DogeOS**, the EVM app layer for Dogecoin. Anyone can launch a token in seconds, trade it on a fair bonding curve, and watch it graduate to **DogSwap**, our DEX, automatically when the curve fills.

**Live on DogeOS testnet now.** Mainnet follows the DogeOS mainnet launch.

<p align="center"><img src="assets/stats.svg" width="100%" alt="Testnet so far: 222 tokens launched, 37 graduated, 6.4M DOGE volume, 320K trades"></p>

## How it works

<table>
<tr>
<td valign="top"><img src="assets/spacer.svg" width="180" height="1" alt=""><br><b>01 Launch</b><br>Pick a name, picture and ticker. A fair launch costs 1 DOGE. No code and no presale.</td>
<td valign="top"><img src="assets/spacer.svg" width="180" height="1" alt=""><br><b>02 Trade</b><br>Everyone buys and sells on the same bonding curve from the first block, with anti-snipe protection.</td>
<td valign="top"><img src="assets/spacer.svg" width="180" height="1" alt=""><br><b>03 Graduate</b><br>When the curve fills, the token and its liquidity move to DogSwap automatically.</td>
<td valign="top"><img src="assets/spacer.svg" width="180" height="1" alt=""><br><b>04 Keep trading</b><br>Locked liquidity, live charts, limit orders, take profit and stop loss on DogSwap.</td>
</tr>
</table>

## Why DogStarter

- **Fair for everyone.** One bonding curve, the same price rules for every wallet, and an anti-snipe fee in the first seconds.
- **Graduation is automatic.** No waiting for a team to list your token. A full curve moves straight to DogSwap.
- **Liquidity stays locked.** Graduated pools are locked, so the floor cannot be pulled.
- **Made for Dogecoin people.** Sign in with MyDoge, MetaMask or WalletConnect, or with email, Google and X through the DogeOS SDK.
- **Built to be watched.** DogLive lets creators stream next to their chart, and fans can tip them in DOGE.

<p align="center"><img src="assets/features.svg" width="100%" alt="What you can do: launch, fair trading, auto graduation, DogSwap DEX, DogLive, sign in your way"></p>

## Roadmap

- [x] Launchpad and DogSwap live on DogeOS testnet
- [x] All testnet contracts verified on Sourcify
- [x] Automated security scans of contracts v1.0
- [ ] Professional manual audit
- [ ] Safe multisig as contract owner on mainnet
- [ ] Mainnet launch, following the DogeOS mainnet

## Get started on testnet

<table>
<tr><td valign="top"><img src="assets/spacer.svg" width="390" height="1" alt=""><br><b>1. Add DogeOS testnet to your wallet</b><br>DogStarter adds and switches the network for you when you connect. To add it by hand, use the details on the right.</td>
<td valign="top"><img src="assets/spacer.svg" width="390" height="1" alt=""><br><b>Network details</b><br>Name: <code>DogeOS Testnet</code><br>Chain ID: <code>6281971</code><br>RPC: <code>https://rpc.testnet.dogeos.com</code><br>Explorer: <a href="https://dogeos-testnet.l2scan.co">dogeos-testnet.l2scan.co</a><br>Currency: <code>DOGE</code></td></tr>
<tr><td valign="top"><b>2. Get test DOGE</b><br>Claim free test DOGE from the DogeOS testnet faucet. Test DOGE has no real value.</td>
<td valign="top"><b>3. Launch or trade</b><br>Open <a href="https://dogstarter.dog">dogstarter.dog</a>, connect, and launch a token or buy one from the board.</td></tr>
</table>

## FAQ

<details><summary><b>Is DogStarter live on mainnet?</b></summary><br>Not yet. DogStarter runs on DogeOS testnet today. Mainnet follows the DogeOS mainnet launch.</details>
<details><summary><b>How much does it cost to launch a token?</b></summary><br>A fair launch costs 1 DOGE, plus network gas. There is no presale and no code to write.</details>
<details><summary><b>What happens when a token graduates?</b></summary><br>When the bonding curve fills, the token and its liquidity move to DogSwap automatically, and the liquidity is locked.</details>
<details><summary><b>Are the contracts audited?</b></summary><br>Contracts v1.0 are checked with automated security scans, unit and fuzz tests, and static analysis. A professional manual audit is planned before mainnet. See the <a href="security/">security scan report</a>.</details>
<details><summary><b>Which wallets can I use?</b></summary><br>MyDoge, MetaMask and WalletConnect wallets, or sign in with email, Google or X through the DogeOS SDK.</details>
<details><summary><b>How do I report a bug?</b></summary><br>Email <a href="mailto:contact@dogstarter.dog">contact@dogstarter.dog</a>. Please report security issues privately first.</details>

## Security

- All testnet contracts are verified on Sourcify and the DogeOS explorer.
- Every wallet transaction shows a clear confirm screen with exact-amount approvals.
- Contracts v1.0 are checked with automated security scans (FYEO Scanner), unit and fuzz tests, and static analysis. A professional manual audit is planned. Read the [security scan report](security/).
- Admin changes go through an on-chain timelock (Control contract below). On mainnet the owner is a Safe multisig.

Found a bug? Email **contact@dogstarter.dog** and please report it privately first.

## Testnet contracts v1.0

DogeOS testnet, chain ID `6281971`. Click an address to open it in the explorer.

<table>
<tr><th align="left">Contract</th><th align="left">What it does</th><th align="left">Address</th></tr>
<tr><td><b>Launchpad factory</b></td><td>Creates every token and runs its bonding curve</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x7E6D018a10e0aA82912c8177d014e807B9a13C0D"><code>0x7E6D018a10e0aA82912c8177d014e807B9a13C0D</code></a></td></tr>
<tr><td><b>Control (timelock)</b></td><td>Delays every admin change on-chain</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x9bc2861DD95ad8cC70D3e188E8574101d5A5016E"><code>0x9bc2861DD95ad8cC70D3e188E8574101d5A5016E</code></a></td></tr>
<tr><td><b>Fee ledger</b></td><td>Records and splits platform fees</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x3C0D230a78C3878E6aB736b36556818701C8Ee4E"><code>0x3C0D230a78C3878E6aB736b36556818701C8Ee4E</code></a></td></tr>
<tr><td><b>Holder rewards</b></td><td>Shares rewards with token holders</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xe0FD4aA1a0334Af2A04212A2F3e3D7Dd727E0763"><code>0xe0FD4aA1a0334Af2A04212A2F3e3D7Dd727E0763</code></a></td></tr>
<tr><td><b>Payments (Boost)</b></td><td>Takes payments for token boosts</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xe659a33250f885CA7715eC2568e23eCd35e9bCb9"><code>0xe659a33250f885CA7715eC2568e23eCd35e9bCb9</code></a></td></tr>
<tr><td><b>DogSwap factory</b></td><td>Creates pools for graduated tokens</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xBfD1E06b4cec6d768f31bcD9a0ea0e1B34e63845"><code>0xBfD1E06b4cec6d768f31bcD9a0ea0e1B34e63845</code></a></td></tr>
<tr><td><b>DogSwap router</b></td><td>Swaps in graduated pools</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xf7B76092428012dDEE43DCEc38060545f7208734"><code>0xf7B76092428012dDEE43DCEc38060545f7208734</code></a></td></tr>
<tr><td><b>DogSwap OpenFactory</b></td><td>Creates community pools</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x59980f09C56C33B250CfFDaD53307EA12244b978"><code>0x59980f09C56C33B250CfFDaD53307EA12244b978</code></a></td></tr>
<tr><td><b>DogSwap OpenRouter</b></td><td>Swaps in community pools</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xd25F673f275Ca33B8E9bc27c2ABC4554a94F7096"><code>0xd25F673f275Ca33B8E9bc27c2ABC4554a94F7096</code></a></td></tr>
<tr><td><b>Aggregator</b></td><td>Finds the best multi-hop route</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x457af02E264EcE2345B79e8547BB16d31b114655"><code>0x457af02E264EcE2345B79e8547BB16d31b114655</code></a></td></tr>
<tr><td><b>LP Locker</b></td><td>Locks liquidity</td><td><a href="https://dogeos-testnet.l2scan.co/address/0xAb6036A79488045a46015D8d36D198E1880710e5"><code>0xAb6036A79488045a46015D8d36D198E1880710e5</code></a></td></tr>
<tr><td><b>Orders</b></td><td>Limit orders, take profit, stop loss and DCA</td><td><a href="https://dogeos-testnet.l2scan.co/address/0x3A1b54F4EdF400EA94Dc6ad4FA34e79647baC741"><code>0x3A1b54F4EdF400EA94Dc6ad4FA34e79647baC741</code></a></td></tr>
</table>

## Links

<table>
<tr><td valign="top"><img src="assets/spacer.svg" width="250" height="1" alt=""><br><b>App</b><br><a href="https://dogstarter.dog">dogstarter.dog</a><br><a href="https://swap.dogstarter.dog">swap.dogstarter.dog</a></td>
<td valign="top"><img src="assets/spacer.svg" width="250" height="1" alt=""><br><b>Social</b><br><a href="https://x.com/dogstarterhq">X @dogstarterhq</a><br><a href="https://t.me/dogstarter">Telegram channel</a> · <a href="https://t.me/dogstarter_dog">Community chat</a></td>
<td valign="top"><img src="assets/spacer.svg" width="250" height="1" alt=""><br><b>Contact and assets</b><br><a href="mailto:contact@dogstarter.dog">contact@dogstarter.dog</a><br><a href="mydoge-listing/">MyDoge listing assets</a></td></tr>
</table>

<p align="center"><a href="https://dogstarter.dog"><img src="assets/footer.svg" width="100%" alt="DogStarter. Such launch. Very fair. Wow."></a></p>
