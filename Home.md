<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SafeVault and Vault Coin Wiki</h1><p>Welcome to the public documentation hub for <strong>SafeVault</strong> and <strong>Vault Coin (VLT)</strong>.</p><p>This Wiki <em>records the development</em> journey, approved designs, technical decisions, security boundaries, testing progress, and verified deployment status of <em>both projects.</em><br><br><strong>Confirmed</strong> facts are kept <strong>separate</strong> from proposed features and future plans.<br>

<br>_____________________________________________</p>

Project Directory
<html><head>
</head><body><h1>
Vault Coin (VLT)

Vault Coin is an owner-managed ERC-20 token built using an ERC-1967 proxy and the OpenZeppelin UUPS upgrade pattern.**


</body>
</html>

This Wiki *records the development* journey, approved designs, technical decisions, security boundaries, testing progress, and verified deployment status of *both projects.*

**Confirmed** facts are kept **separate** from proposed features and future plans.

**Owner-authorized minting within the lifetime ceiling**
**Pause, blacklist, administrative burn, seizure and recovery controls**

Two-step ownership replacement
AI implementation upgrades
Protection against zero-owner renunciation
The lifetime issuance ceiling counts every VLT ever minted.
Burning tokens does not restore minting capacity.


Continue reading:``


[Vault Coin Overview](https://github.com/blackvault-opps/SafeVault_deploy-repo/wiki/Vault-Coin-Overview)
[Vault Coin Control Model](https://github.com/blackvault-opps/SafeVault_deploy-repo/wiki/Vault-Coin-Control-Model)
[Vault Coin Supply and Burning](https://github.com/blackvault-opps/SafeVault_deploy-repo/wiki/Vault-Coin-Supply-and-Burning)
[Vault Coin Deployment Journey](https://github.com/blackvault-opps/SafeVault_deploy-repo/wiki/Vault-Coin-Deployment-Journey)
[Vault Coin Security and Testing](https://github.com/blackvault-opps/SafeVault_deploy-repo/wiki/Vault-Coin-Security-and-Testing)
<h1>SafeVault</h1><p><strong>SafeVault</strong> is the planned decentralized secured vault and asset-management layer for <strong>BlackVault Public Network</strong> and its users.</p><p>SafeVault and the BlackVault Public Network follow these central rules:</p><ol><li><p><strong>The authorized wallet holder</strong> is the only party approved to move assets within <strong>their vault</strong>.</p></li><li><p><strong>SafeVault staff interfaces may support records and alerts</strong>, but they do not control user assets.</p></li><li><p><strong>SafeVault will never expose or exercise a user’s signing authority.</strong></p></li><li><p><strong>SafeVault does not change VLT contract authorizations or rules.</strong></p></li><li><p><strong>Each vault has a predetermined, explicit holder or controller address.</strong></p></li><li><p><strong>Asset transfers require a valid holder-authorized signature or an approved smart-account execution path.</strong></p></li></ol><h1>Recovery</h1><p>Proposed recovery designs require a separate threat-model review before implementation.</p><p>Its development objective is to provide a truly decentralized environment where&nbsp;access and transaction authority remain with the signed holder.<br><br><strong>SafeVault documentation will distinguish between:</strong></p><ul><li><p>Approved design requirements</p></li><li><p>Wallet access and authorization rules</p></li><li><p>Security architecture</p></li><li><p>Supported blockchain networks</p></li><li><p>Asset-management features</p></li><li><p>Development and testing milestones</p></li><li><p>Verified deployment information</p></li></ul><p>SafeVault is a separate project from the Vault Coin smart contract and from the existing Vault Coin multisignature treasury Safe.</p><p><strong>


Continue reading:</strong></p><ul><li><p>[[SafeVault Overview]]</p></li><li><p>[[SafeVault Access Model]]</p></li><li><p>[[SafeVault Security Architecture]]</p></li><li><p>[[SafeVault Development Journey]]</p></li><li><p>[[SafeVault Deployment Status]]</p></li></ul><h2>How the Projects Relate</h2>
Project | Purpose | Current status
-- | -- | --
Vault Coin (VLT) | Owner-managed ERC-20 token | Pre-deployment review
SafeVault | Planned holder-focused wallet environment | Design and development
BlackVault Public Network | Broader public ecosystem and documentation network | Developing

<p>Vault Coin may eventually be supported within SafeVault, but the two projects remain technically and operationally separate. A reference between projects does not establish a shared contract, treasury, owner, deployment or authorization relationship.</p><h2>Current Verified Status</h2><p>Vault Coin’s hardened Phase 2 source has been merged into the repository’s <code inline="">main</code> branch. Its Foundry test suite, stateful invariants, coverage checks, ABI inspection and local deployment rehearsal have passed.</p><p>Vault Coin has <strong>not been deployed</strong>. No verified VLT proxy address, implementation address or deployment transaction currently exists.</p><p>SafeVault does not yet have a verified public blockchain deployment recorded in this Wiki.</p><h2>Documentation Standards</h2><p>Public entries in this Wiki should:</p><ul><li><p>Separate confirmed decisions from proposed ideas</p></li><li><p>Record important changes with dates</p></li><li><p>Link technical claims to repository evidence</p></li><li><p>Distinguish simulations from blockchain deployments</p></li><li><p>Publish contract addresses only after verification</p></li><li><p>Publish transaction hashes when reporting deployments</p></li><li><p>Never contain private keys, recovery phrases, complete private RPC credentials or wallet passwords</p></li></ul><h2>Official Source</h2><p>The canonical Vault Coin technical repository is:</p><p><a href="https://github.com/blackvault-opps/Vault-Coin-VLT-project">blackvault-opps/Vault-Coin-VLT-project</a></p><h2>Wiki Navigation</h2><ul><li><p>[[Vault Coin Overview]]</p></li><li><p>[[SafeVault Overview]]</p></li><li><p>[[Development Journal]]</p></li><li><p>[[Security and Trust Boundaries]]</p></li><li><p>[[Deployment Records]]</p></li><li><p>[[Glossary]]</p></li></ul></body></html><!--EndFragment-->


_____________________________________________

### Vault Coin (VLT)

Vault Coin is an owner-managed ERC-20 token built using an **ERC-1967** proxy and the **OpenZeppelin** UUPS upgrade pattern.

The **approved** VLT design includes:

* Token name: **Vault Coin**
* Symbol: **VLT**
* Decimals: **18**
* Initial supply: **100,000,000 VLT**
* Lifetime issuance: **420,000,000 VLT**
* Holder burning through `burn` and `burnFrom`
* Owner-authorized **minting** within the lifetime ceiling
* **Pause**, **blacklist**, **administrative burn**, **seizure** and **recovery controls**
* **Two-step** ownership replacement
* **AI** implementation **upgrades**
* **Protection** against zero-owner **renunciation**
* The **lifetime** issuance ceiling counts every VLT ever **minted**. 
* **Burning** tokens **does** **not** restore *minting capacity.*\

Vault Coin is an asset that SafeVault will display and manage after successful deployment.

**SafeVault does not change VLT contract ownership or supply rules.**

**Continue reading:**

* [[Vault Coin Overview]]
* [[Vault Coin Control Model]]
* [[Vault Coin Supply and Burning]]
* [[Vault Coin Deployment Journey]]
* [[Vault Coin Security and Testing]]

_____________________________________________\

# SafeVault

**SafeVault** is the planned decentralized secured vault and asset-management layer for **BlackVault Public Network** and its users.

SafeVault and the BlackVault Public Network follow these central rules:

1. **The authorized wallet holder** is the only party approved to move assets within **their vault**.

2. **SafeVault staff interfaces may support records and alerts**, but they do not control user assets.

3. **SafeVault will never expose or exercise a user’s signing authority.**

4. **SafeVault does not change VLT contract authorizations or rules.**

5. **Each vault has a predetermined, explicit holder or controller address.**

6. **Asset transfers require a valid holder-authorized signature or an approved smart-account execution path.**

# Recovery

Proposed recovery designs require a separate threat-model review before implementation.

Its development objective is to provide a truly decentralized environment where access and transaction authority remain with the signed holder. 

**SafeVault documentation will distinguish between:**

* Approved design requirements
* Wallet access and authorization rules
* Security architecture
* Supported blockchain networks
* Asset-management features
* Development and testing milestones
* Verified deployment information

SafeVault is a separate project from the Vault Coin smart contract and from the existing Vault Coin multisignature treasury Safe.

**Continue reading:**

* [[SafeVault Overview]]
* [[SafeVault Access Model]]
* [[SafeVault Security Architecture]]
* [[SafeVault Development Journey]]
* [[SafeVault Deployment Status]]

## How the Projects Relate

| Project                       | Purpose                                            | Current status         |
| ----------------------------- | -------------------------------------------------- | ---------------------- |
| **Vault Coin (VLT)**          | Owner-managed ERC-20 token                         | Pre-deployment review  |
| **SafeVault**                 | Planned holder-focused wallet environment          | Design and development |
| **BlackVault Public Network** | Broader public ecosystem and documentation network | Developing             |

Vault Coin may eventually be supported within SafeVault, but the two projects remain technically and operationally separate. A reference between projects does not establish a shared contract, treasury, owner, deployment or authorization relationship.

## Current Verified Status

Vault Coin’s hardened Phase 2 source has been merged into the repository’s `main` branch. Its Foundry test suite, stateful invariants, coverage checks, ABI inspection and local deployment rehearsal have passed.

Vault Coin has **not been deployed**. No verified VLT proxy address, implementation address or deployment transaction currently exists.

Current Status

SafeVault™ is currently in its private design and pre-deployment phase.

At this stage:

The architecture and security model are under development.

Production deployment has not been authorized.

The software has not been independently audited.

SafeVault should not be treated as a finished wallet product.

No representation is made that funds can presently be stored, recovered, or transferred through SafeVault.

Vault Coin integration remains subject to successful testing and deployment.

SafeVault does not yet have a verified public blockchain deployment recorded in this Wiki.

## Documentation Standards

Public entries in this Wiki should:

* Separate confirmed decisions from proposed ideas
* Record important changes with dates
* Link technical claims to repository evidence
* Distinguish simulations from blockchain deployments
* Publish contract addresses only after verification
* Publish transaction hashes when reporting deployments
* Never contain private keys, recovery phrases, complete private RPC credentials or wallet passwords

## Official Source

The canonical Vault Coin technical repository is:

[[blackvault-opps/Vault-Coin-VLT-project](https://github.com/blackvault-opps/Vault-Coin-VLT-project)](https://github.com/blackvault-opps/Vault-Coin-VLT-project)

## Wiki Navigation

* [[Vault Coin Overview]]
* [[SafeVault Overview]]
* [[Development Journal]]
* [[Security and Trust Boundaries]]
* [[Deployment Records]]
* [[Glossary]]


SafeVault™ is experimental software under active development. It is not a bank, exchange, brokerage, investment product, or custodial service. Nothing in this repository constitutes financial, legal, investment, or security advice.

Use of production blockchain assets must remain disabled until the relevant components have been tested, reviewed, and explicitly approved for deployment.

Ownership and Licensing

Copyright © 2026 BlackVault Public Network™. All rights reserved.

No open-source licence or permission for redistribution, production deployment, or commercial use is granted unless a licence is added to this repository in writing.
<p>_____________________________________________\</p>