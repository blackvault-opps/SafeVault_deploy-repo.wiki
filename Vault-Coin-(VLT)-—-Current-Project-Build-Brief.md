<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Vault Coin (VLT) — Current Project Build Brief</span></h1><p><strong><span>Updated:</span></strong><span> September 4, 2026</span><br><strong><span>Project owner:</span></strong><span> BlackVault Public Network</span><br><strong><span>Asset name:</span></strong><span> Vault Coin</span><br><strong><span>Token symbol:</span></strong><span> VLT</span><br><strong><span>Current build stage:</span></strong><span> Phase 2 — live read-only Sepolia verification</span></p><h2><span>Today’s verified update</span></h2><p><span>Vault Coin advanced to a new clean main-branch baseline today. PR #6, </span><strong><span>Document post-merge Phase 2 validation</span></strong><span>, has been merged into </span><code dir="ltr"><span>main</span></code><span>, and the repository now points to merge commit </span><code dir="ltr"><a href="https://github.com/blackvault-opps/Vault-Coin-VLT-project/commit/55c505bb2859fba492b39c4a37c7f85e4bc59ba7"><span>55c505bb2859fba492b39c4a37c7f85e4bc59ba7</span></a></code><span>. Foundry CI run #19 completed successfully after the merge.</span></p><p><span>PR #6 updated the official Sepolia preflight record without changing the Vault Coin contract. The tested VLT implementation from PR #5 remains intact, while the repository documentation now accurately records the completed code-validation stage and the transition into live, read-only Sepolia verification.</span></p><h2><span>Project overview</span></h2><p><span>Vault Coin is BlackVault Public Network’s native blockchain asset. It is being developed as an independently deployed cryptocurrency with its own verified smart-contract system, public blockchain record and future support inside SafeVault.</span></p><p><span>VLT is not a points balance, membership credit, Telegram currency or subscription product. It is an ERC-20 blockchain token designed for direct ownership, wallet-to-wallet transfers and use across compatible decentralized applications and services.</span></p><h2><span>What Vault Coin provides</span></h2><p><span>Vault Coin gives users a transferable digital asset that can be held in any compatible wallet, including the BlackVault-developed SafeVault wallet when that application launches. Its blockchain record makes token balances, transfers, supply changes and contract activity independently verifiable.</span></p><p><span>The project is designed around four principles:</span></p><ul data-spread="false"><li><p><strong><span>Real ownership:</span></strong><span> VLT is held at the blockchain address controlled by its holder.</span></p></li><li><p><strong><span>Portable access:</span></strong><span> VLT can be displayed and transferred through compatible wallets and decentralized applications.</span></p></li><li><p><strong><span>Defined supply:</span></strong><span> issuance is governed by a published initial supply and maximum cap.</span></p></li><li><p><strong><span>Visible operations:</span></strong><span> contract activity is recorded on-chain and can be reviewed through supported block explorers.</span></p></li></ul><h2><span>Confirmed token framework</span></h2>
Feature | Current specification
-- | --
Token standard | ERC-20
Name | Vault Coin
Symbol | VLT
Decimals | 18
Initial supply | 100,000,000 VLT
Maximum supply | 420,000,000 VLT
Upgrade model | UUPS proxy architecture
Ownership model | Two-step owner transfer
Minting | Owner-authorized and limited by the maximum supply
Holder burn | Supported
Allowance burn | Supported through burnFrom
Administrative burn | Supported with the confirmed token-fee behavior
Transfer pause | Supported
Address controls | Blacklisting and controlled confiscation supported
Contract recovery | Limited to ETH or ERC-20 assets held by the token proxy

<h2><span>Suggested GitHub commit</span></h2><p><strong><span>Commit title:</span></strong><span> </span><code dir="ltr"><span>docs: update Vault Coin briefing after PR #6</span></code></p><p><strong><span>Extended description:</span></strong><span> Record PR #6 merge commit </span><code dir="ltr"><span>55c505bb2859fba492b39c4a37c7f85e4bc59ba7</span></code><span>, successful Foundry CI run #19, the verified 53-test and 128,000-call baseline, completion of Phase 2 repository validation, and the transition to live read-only Sepolia verification followed by fork-based deployment simulation.</span></p><!--EndFragment-->
</body>
</html>Vault Coin (VLT) — Current Project Build Brief

Updated: September 4, 2026
Project owner: BlackVault Public Network
Asset name: Vault Coin
Token symbol: VLT
Current build stage: Phase 2 — live read-only Sepolia verification

Today’s verified update

Vault Coin advanced to a new clean main-branch baseline today. PR #6, Document post-merge Phase 2 validation, has been merged into main, and the repository now points to merge commit [55c505bb2859fba492b39c4a37c7f85e4bc59ba7](https://github.com/blackvault-opps/Vault-Coin-VLT-project/commit/55c505bb2859fba492b39c4a37c7f85e4bc59ba7). Foundry CI run #19 completed successfully after the merge.

PR #6 updated the official Sepolia preflight record without changing the Vault Coin contract. The tested VLT implementation from PR #5 remains intact, while the repository documentation now accurately records the completed code-validation stage and the transition into live, read-only Sepolia verification.

Project overview

Vault Coin is BlackVault Public Network’s native blockchain asset. It is being developed as an independently deployed cryptocurrency with its own verified smart-contract system, public blockchain record and future support inside SafeVault.

VLT is not a points balance, membership credit, Telegram currency or subscription product. It is an ERC-20 blockchain token designed for direct ownership, wallet-to-wallet transfers and use across compatible decentralized applications and services.

What Vault Coin provides

Vault Coin gives users a transferable digital asset that can be held in any compatible wallet, including the BlackVault-developed SafeVault wallet when that application launches. Its blockchain record makes token balances, transfers, supply changes and contract activity independently verifiable.

The project is designed around four principles:

Real ownership: VLT is held at the blockchain address controlled by its holder.

Portable access: VLT can be displayed and transferred through compatible wallets and decentralized applications.

Defined supply: issuance is governed by a published initial supply and maximum cap.

Visible operations: contract activity is recorded on-chain and can be reviewed through supported block explorers.

Confirmed token framework

Feature

Current specification

Token standard

ERC-20

Name

Vault Coin

Symbol

VLT

Decimals

18

Initial supply

100,000,000 VLT

Maximum supply

420,000,000 VLT

Upgrade model

UUPS proxy architecture

Ownership model

Two-step owner transfer

Minting

Owner-authorized and limited by the maximum supply

Holder burn

Supported

Allowance burn

Supported through burnFrom

Administrative burn

Supported with the confirmed token-fee behavior

Transfer pause

Supported

Address controls

Blacklisting and controlled confiscation supported

Contract recovery

Limited to ETH or ERC-20 assets held by the token proxy

Ownership renunciation is disabled so that control of the upgradeable contract cannot be accidentally abandoned. Ownership transfers use a two-step acceptance process, reducing the risk of assigning control to the wrong address.

Supply model

Vault Coin begins with an initial supply of 100,000,000 VLT. The contract permits additional owner-authorized minting, but total supply can never exceed 420,000,000 VLT.

Burning permanently removes tokens from circulation. Holders can burn their own VLT, approved spenders can use burnFrom, and the confirmed administrative model contains an owner-controlled burn function with its defined token-fee behavior. The contract’s supply cap remains enforceable through future authorized minting.

Contract administration

Vault Coin uses an owner-controlled model so the project can maintain its contract, respond to confirmed security or operational events and introduce reviewed upgrades without replacing the token address.

The administrative framework includes:

Pause and unpause controls

Address blacklisting

Controlled token confiscation to a selected destination

Administrative burning under the confirmed operating model

Owner-authorized upgrades

Recovery of unrelated ETH or ERC-20 assets sent to the proxy contract

These controls form part of the published VLT model and are covered by the project’s test suite.

Upgradeable architecture

Vault Coin uses the UUPS upgrade pattern. The token operates through a stable proxy address while the implementation can be replaced through an authorized upgrade. This allows reviewed improvements to be introduced without requiring holders to migrate to a different token contract.

The deployment system initializes ownership, token configuration and the first supply through the proxy. Initialization protection prevents the deployed contract from being initialized a second time.

Verified development record

The current main repository baseline is:

55c505bb2859fba492b39c4a37c7f85e4bc59ba7

The latest verified development record includes:

PR #5 merged the hardened VLT controls and Sepolia preflight implementation

PR #6 merged the completed Phase 2 repository-validation record

Foundry CI run #19 passed on the new main baseline

Formatting, linting and compilation passed with zero lint warnings

53 tests passed with 0 failures and 0 skipped tests

40 unit tests, 10 Sepolia-focused tests, 2 deployment tests and 1 invariant suite

Fuzz testing completed with 256 runs

Invariant testing completed with 256 runs and 128,000 calls, with 0 reverts

ABI inspection passed

VaultCoin coverage reached 96.61% of lines, 97.71% of statements, 85.00% of branches and 96.30% of functions

The local deployment rehearsal passed using Foundry v1.8.1

The local script recorded 2,937,846 gas on the Foundry development chain

The local rehearsal proves that the deployment sequence executes successfully. Its gas result is retained as a development measurement; the live Sepolia fork simulation will calculate the network-specific deployment estimate.

Current build phase

The contract implementation, automated testing, local deployment rehearsal and repository-validation report are complete for the current main baseline. Vault Coin is now at the live read-only Sepolia verification gate within Phase 2.

This gate connects the tested repository to the real Sepolia environment without signing or broadcasting a transaction. It confirms:

The RPC connection reports Sepolia chain ID 11155111

The Safe treasury address contains deployed contract bytecode

The Safe reports its expected owners and 3-of-4 threshold

The selected deployer address is visible on Sepolia

The deployer’s Sepolia ETH balance can be read

Current network fee inputs can be collected for simulation

The confirmed Safe treasury address for this review is:

0xc1cC3138699e07B6d7b990DBa8fAE30b332a1eA6

The MetaMask address 0x9D00701A151A60cEC42Dd75be82c5DDE71f58DE5 remains the recorded deployer candidate and can be formally assigned during the live-environment review.

What can be validated next

The following work can proceed without a wallet signature or blockchain broadcast:

Confirm the RPC connection and Sepolia chain ID.

Read the Safe contract bytecode directly from Sepolia.

Read and record the Safe owners and signing threshold.

Read the deployer’s Sepolia ETH balance.

Run the complete Foundry suite again against the current main commit.

Start a local Sepolia fork from the live network state.

Simulate deployment of the Vault Coin implementation and ERC1967 proxy on that fork.

Record implementation gas, proxy initialization gas and the combined maximum estimate.

Calculate the deployment funding target using the simulated maximum plus the approved 50% working buffer.

Confirm the explorer-verification command and constructor/initializer records.

This verification produces the final evidence package needed for a deployment decision while leaving the real Sepolia state unchanged.

Sepolia deployment model

The planned testnet deployment creates:

The Vault Coin implementation contract

The ERC1967 proxy used as the public VLT contract

The initialized ownership configuration

The initial 100,000,000 VLT supply at the confirmed recipient address

The public deployment and verification record

The proxy address will become the official Sepolia VLT token address. The implementation address will be documented separately so users and reviewers can verify the upgrade architecture accurately.

Safe treasury relationship

The primary BlackVault Safe is intended to support treasury and contract-governance responsibilities after its Sepolia configuration is confirmed. The deployer, contract owner, Safe treasury and initial token recipient are documented as separate roles even when one address temporarily performs more than one function.

This separation keeps deployment activity, long-term ownership and token allocation understandable from the first public testnet record.

SafeVault integration

SafeVault is being developed as BlackVault’s own public, multichain cryptocurrency wallet. Once VLT is deployed and its contract address is verified, SafeVault will recognize Vault Coin as a supported blockchain asset.

VLT holders will not be restricted to SafeVault. Vault Coin will remain accessible through compatible decentralized wallets and applications. SafeVault will provide the dedicated BlackVault experience while preserving the portability expected from an ERC-20 token.

Next approval gate

The next repository-approved gate is the Sepolia fork deployment simulation. It begins after the live read-only network facts are recorded and confirms:

The repository remains at the verified main baseline

Formatting, compilation and all 53 tests continue to pass

The deployment script accepts Sepolia chain ID 11155111

The UUPS implementation and ERC1967 proxy deploy correctly against a current Sepolia fork

Initialization protection remains effective

The deployer, owner, Safe and initial recipient roles are recorded accurately

The calculated funding target uses the fork result plus the approved 50% buffer

Contract verification configuration is ready

Successful completion of this gate makes the repository technically ready for the later Sepolia deployment decision. The broadcast itself remains a distinct milestone.

Current project status

Project area

Status

Main repository baseline

55c505bb2859fba492b39c4a37c7f85e4bc59ba7

PR #6

Merged

Foundry CI run #19

Passed

VLT contract implementation

Complete for current baseline

Automated contract tests

53 passing

Invariant verification

128,000 calls completed

Local deployment rehearsal

Complete

Phase 2 repository validation

Complete

Live read-only Sepolia verification

Current gate

Sepolia fork deployment simulation

Next gate

Sepolia contract deployment

Later deployment milestone

SafeVault VLT support

Planned after verified deployment

Mainnet release

Future phase

Suggested GitHub commit

Commit title: docs: update Vault Coin briefing after PR #6

Extended description: Record PR #6 merge commit 55c505bb2859fba492b39c4a37c7f85e4bc59ba7, successful Foundry CI run #19, the verified 53-test and 128,000-call baseline, completion of Phase 2 repository validation, and the transition to live read-only Sepolia verification followed by fork-based deployment simulation.