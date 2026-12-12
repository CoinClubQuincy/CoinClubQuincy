# R. Quincy Jones

**Founder · Software Architect · Developer Relations · Public Speaker**  
Phoenix, Arizona

[LinkedIn](https://www.linkedin.com/in/quincy-jones-456b97160/) · [Bureauify](https://bureauify.com) · [Executive résumé (PDF)](assets/R-Quincy-Jones-Executive-Resume.pdf) · [Medium](https://medium.com/@quincyj) · [Developer forum](https://www.xdc.dev/yourbroquincy) · [YouTube](https://www.youtube.com/@YourBroQuincy) · [X](https://x.com/YourBroQuincy)

## Bureauify

**[Bureauify — Founder & Principal Engineer](https://bureauify.com)** · Live government search engine. Finds and explains public information. **100M+ records · 110+ supplementary data feeds** (company-reported).

[Data sources](https://bureauify.com/data) · [Changelog](https://bureauify.com/changelog) · [Technical documentation](https://docs.bureauify.com)

<details>
<summary><strong>Engineering scope and architecture</strong></summary>

Product architecture, data ingestion, search, applications, cloud infrastructure, identity and production verification.
**Stack:** React, TypeScript, Python, Lambda, API Gateway, DynamoDB, OpenSearch, Cognito, S3, CloudFront, EventBridge, CloudFormation.

```mermaid
flowchart LR
    S[Official government sources] --> I[Ingestion and indexing]
    I --> Q[Search and retrieval]
    Q --> U[Public search and orientation]
    U --> E[Original government records]
```

[Data sources and methodology](https://bureauify.com/data).

</details>

## Selected Public Works

- **[ARC — Augmented Runtime Command & Control](https://github.com/CoinClubQuincy/Augmented-Runtime-Command-Control-Server)** — Control system for authorized AI automation, infrastructure operations and outcome verification. [Demonstration](https://github.com/CoinClubQuincy/Augmented-Runtime-Command-Control-Server#five-minute-demonstration) (synthetic).
- **[NetRunner](https://github.com/CoinClubQuincy/Netrunner)** — Voice-first iPhone interface for local AI, persistent personal context and authorized remote computing. Pre-release.

<details>
<summary><strong>Four additional selected works</strong></summary>

- **[CoinClub Framework](https://github.com/CoinClubQuincy/CoinClub_Framework)** — Python framework for building applications across multiple blockchain networks.
- **[AWS CloudFormation Infrastructure Library](https://github.com/CoinClubQuincy/AWS-CloudFormation-Infrastructure-Library)** — Reusable infrastructure templates for AWS networking, APIs, databases, storage and deployment.
- **[XRC-SHARES](https://github.com/CoinClubQuincy/XRC-SHARES)** — Proposed standard for programmable ownership and dividend distribution. [Original proposal](https://www.xdc.dev/yourbroquincy/a-new-xip-proposal-to-tokenize-dapps-with-dividend-yielding-tokens-on-the-xdc-network-5659).
- **[Interface Model Language (IML)](https://github.com/CoinClubQuincy/Contract_Interface_Model_Language)** — Architectural direction for generating dynamic interfaces from structured definitions; extends the original smart-contract prototype.

</details>

<details>
<summary><strong>Architecture: NetRunner and ARC</strong></summary>

```mermaid
flowchart LR
    H[Human objective] --> S[Stella: local context]
    S --> A[Local authority]
    A -->|Scoped delegation| R[ARC runtime]
    R --> P{Policy and approval}
    P -->|Authorized| W[Independent workers]
    P -->|Blocked| H
    W --> V[Verification and receipts]
    V --> S
```

Design overview, not live-runtime certification. [ARC architecture and demo](https://github.com/CoinClubQuincy/Augmented-Runtime-Command-Control-Server#system-architecture) · [NetRunner architecture](https://github.com/CoinClubQuincy/Netrunner#architecture).

</details>

## Professional record at a glance

- **Engineering:** Professional software development since 2018; cloud infrastructure, financial systems and developer platforms.
- **Credentials:** [Three previously earned AWS Associate certifications](#professional-certifications).
- **External contributions:** [Merged work at DefiLlama and Electric Capital](#open-source-contributions).
- **Publications:** [Nasdaq, FinTech Magazine and TabbFORUM](#publications).
- **Institutional engagements:** [CoinDesk Consensus, ETHDenver, Ripple APEX](#public-speaking) · [Hedera and ETHDenver judging](#hackathons-and-judging).

## Personal statement

I build systems that make complex institutions and computing environments easier to understand and operate. My background spans cloud engineering, private equity, distributed systems and developer relations. I believe technology should expand human capability, not replace human judgment. I design for legibility, explicit authority and verifiable outcomes.

[Projects](#selected-public-works) · [Bureauify](#bureauify) · [Experience](#professional-experience) · [Recognition](#recognition) · [Speaking](#public-speaking) · [Hackathons](#hackathons-and-judging) · [Podcasts](#podcasts-and-interviews) · [Appearances](#public-appearances) · [Publications](#publications) · [Contributions](#open-source-contributions) · [Certifications](#professional-certifications) · [Historical projects](#historical-engineering-portfolio)

## Professional Experience

- **Bureauify — Founder & Principal Engineer (2026–present)** — Institutional intelligence, search, governed automation; ARC and NetRunner engineering.
- **XDC Foundation — Engineering & Developer Relations (2021–present)** — AWS infrastructure, distributed systems, nodes, SDKs, standards, partner integrations, developer support, workshops and technical communication. [Developer work](https://www.xdc.dev/yourbroquincy) · [Role attribution](https://hol.org/hederaai).
- **AZ Crown Investments — Cloud Development & Financial Systems (2019–2021)** — Private equity, lending, underwriting, credit analysis, AWS migration, serverless applications and infrastructure for acquired businesses.
- **Lift Locker — Freelance Full-Stack Developer (2018–2019)** — Employee-management application, SQL, cloud hosting, mapping and developer handoff. [Source code](https://github.com/CoinClubQuincy/Lift-Locker).
- **Independent development & entrepreneurship (Early career)** — Application development, wallet projects, startup experimentation and freelance delivery.

**Engineering focus:** AWS, Python, TypeScript, React, search and data infrastructure, distributed systems, API design, authorization, dynamic interfaces, developer experience and human augmentation.

## Recognition

- **FinTech Magazine (2022)** — “well-suited to break down the fundamentals of blockchain-based technologies for general audiences.” [Author biography](https://fintechmagazine.com/digital-payments/opinion-real-world-use-cases-for-nfts-in-finance-and-trade).
- **International SDK launch (2021)** — Quoted as an XDC Foundation developer on multiplatform SDKs for iOS, Android, .NET, Java and Go. [Press release](https://www.accessnewswire.com/newsroom/en/blockchain-and-cryptocurrency/xdc-network-launches-sdks-to-provide-ios-android-and-java-developers-e-667512) · [CryptoNinjas](https://www.cryptoninjas.net/2021/10/11/enterprise-grade-hybrid-blockchain-xdc-network-unveils-new-multi-platform-sdk/) · [Qwoted](https://app.qwoted.com/sources/quincy-jones).
- **Genfinity (2024)** — “prominent developer advocate at XDC”; prior technical discussions informed questions to executive director Billy Sebell. [Article](https://genfinity.io/2024/07/15/empowering-global-finance-a-deep-dive-into-the-xdc-foundations-vision/).
- **XDC Foundation** — Python SDK forked from my original repository. [Foundation GitHub](https://github.com/xdcfoundation) · [Original SDK](https://github.com/CoinClubQuincy/XDC_Python_SDK_V1). Fork provenance, not adoption.
- **XDC Foundation (2023)** — Credited for reusable developer templates and agreement automation. [Developer ecosystem article](https://xdc.org/articles/vantage-point-growing-developer) · [Foundation recap](https://xdc.org/articles/xdc-weekly-jul-16).
- **Genfinity (2026)** — Cited my institutional-adoption argument in a subsequent HashPack discussion. [Article](https://genfinity.io/2026/09/10/cross-chain-builder-spotlight-xdc-algorand-hedera-builders-interview/).
- **Ray Fuentes (2026)** — Named among his executive and industry interview subjects. [Professional retrospective](https://rayfuentes.io/from-setback-to-scale-what-i-built-after-linqto-and-why-im-taking-a-step-back/).

## Public Speaking

- **CoinDesk — Consensus 2023 (Austin):** XDC 2.0 presentation with Princeton professor Pramod Viswanath; technical demonstrations and automation at scale. [Event recap](https://xdc.org/articles/xdc-network-makes-a-splash-at-consensus-2023) · [Press release](https://finance.yahoo.com/news/xdc-network-makes-splash-consensus-140000099.html) · [Conference interview](https://xdc.org/articles/xdc-weekly-may-14) · [Conference engagement history](#public-appearances).
- **ETHDenver (2024, Denver):** *The Future of Tokenization and the Demand for Cryptocurrency.* [Presentation catalog](https://streameth.org/ethereum-denver/ethdenver-2024?tab=videos) · [Sponsor judging](#hackathons-and-judging).
- **Ripple APEX (2021, Las Vegas):** XRPL Developer Summit technical speaker. [Presentation](https://www.youtube.com/watch?v=Y9QzqlZbxeA).
- **XRP Las Vegas (2023–2025):** 2023 — invited speaker on XRPL liquidity; 2024 — scheduled *A Multichain World & Interoperability* panel, moderated by journalist Rachel Wolfson (organizer correspondence; stage recordings unresolved). 2024–2025 — recorded conference interviews. [Conference site](https://www.xrplasvegas.com/) · [Interview record](#podcasts-and-interviews).
- **onXDC Live (2023, Austin):** Three program-listed sessions on decentralized applications, enterprise infrastructure and developer ecosystems. [Agenda](https://www.onxdc.io/events) · [Event release](https://www.finanznachrichten.de/nachrichten-2023-08/59829420-blockchain-event-onxdc-live-debuts-in-austin-texas-on-august-25-26-015.htm) (scheduled sessions).
- **XDC Foundation (2022):** Named developer discussion leader. [Announcement](https://www.xdc.dev/lance/build-it-on-xdc-twitter-space-4na0) (scheduled); functional NFT workshop [Announcement](https://www.xdc.dev/tpada13/developer-workshop-3-functional-nft-use-cases-5496) (postponed).

## Hackathons and Judging

- **Hedera OpenConvAI (2025):** Expert judge and advisor; Character AI finalist overview and Q&A slot. [Official program](https://hol.org/hederaai) · [Independent coverage](https://genfinity.io/2025/05/29/xdc-network-may-2025-recap/).
- **ETHDenver (2024):** Appointed XDC sponsor judge (organizer-confirmed appointment). [Presentation and conference record](#public-speaking).
- **ETH Toronto (2023, Toronto):** XDC representation and finalist-evaluation involvement (professional correspondence). [Event recap](https://xdc.org/articles/xdc-weekly-aug-13).
- **CoinDesk Web3athon (2023):** Developer workshop instructor — environments, smart contracts and integration. [Workshop](https://www.youtube.com/watch?v=vSsZn-2rkTc).
- **ETHGlobal New York (2023):** Confirmed XDC Foundation partner and media representative; not a judging claim. [Official event](https://ethglobal.com/events/newyork2023) · [Foundation bounty recap](https://www.xdc.dev/lance/eth-new-york-hackathon-mc0).

## Podcasts and Interviews

- **Genfinity (2024–2026):** Institutional adoption, financial infrastructure and developer ecosystems.
  - 2026: [Cross-chain builder spotlight](https://genfinity.io/2026/09/10/cross-chain-builder-spotlight-xdc-algorand-hedera-builders-interview/).
  - 2025: [Plug and Play accelerator](https://genfinity.io/2025/04/02/xdc-network-march-2025-update/) · [Real-world adoption](https://supportgg.podbean.com/e/xdc-show-tokenization-real-world-adoption-the-future-of-digital-assets/) ([Spotify](https://open.spotify.com/episode/7Fa7uwFewcr1Y59ARXb6vj)) · [Breaking Ecosystem Siloes: Book.io and Cask Capital](https://xdc.org/articles/xdc-weekly-sep-21) · [Enterprise adoption](https://supportgg.podbean.com/e/xdc-show-the-crypto-storm-of-adoption-approaches/) · [January XDC Show recap](https://xdc.org/articles/xdc-weekly-jan-19) (possible episode overlap).
  - 2024: [Leadership panel with HashPack CEO May Chan](https://genfinity.io/2024/09/24/the-future-of-blockchain-transformative-developments-from-hashpack-kinetic-xdc-xspectar/) · [Tenity accelerator with managing partner Jonas Thürig](https://genfinity.io/2024/06/13/opportunity-awaits-exploring-tenitys-xdc-accelerator-program/) · [Fathom Protocol](https://genfinity.io/2024/05/30/fathom-protocol-exploring-the-uncharted-territories-of-tokenized-assets-on-xdc/) ([recap](https://xdc.org/articles/xdc-weekly-may-19)) · [November XDC Show](https://xdc.org/articles/xdc-weekly-nov-24) · [Consensus interview](#public-appearances).
- **XDC Foundation (2021–2025):** [2021 — Interviewed Princeton professor Pramod Viswanath](https://www.youtube.com/watch?v=jVkm4N2c2N4) · [2025 — Future of financial technology, Anodos Finance, Bonzo Finance and Vestige Labs](https://xdc.org/articles/xdc-weekly-jun-29).
- **Ray Fuentes (2024–2026), former Linqto community manager:** [May 2024 — XRP Las Vegas](https://www.youtube.com/watch?v=Qcya8o8zTAU) · [September 2024 — Live blockchain infrastructure Q&A panel](https://www.youtube.com/watch?v=ibt4xDTNu3k) · [2025 — On-chain finance](https://www.youtube.com/watch?v=671fERB-T3c) · [2026 — Consensus Miami: AI and regulation](https://www.youtube.com/watch?v=jQ8gHvvP0-o). [Conference affiliation](https://www.onxdc.io/events).

## Public Appearances

- **CoinDesk Consensus (Austin, Miami):** [2023 — presentation and demonstrations](#public-speaking) · [2024 — Austin trade finance interview](https://www.youtube.com/watch?v=NajSHsjri34) ([related coverage](https://genfinity.io/2024/06/14/recent-updates-celebrating-five-years-of-xdc-networks-impact/)) · [2026 — Miami interview](https://www.youtube.com/watch?v=_LbwhQScHbk) ([institutional side events](https://genfinity.io/2026/06/04/xdc-network-may-2026-monthly-recap/)) · [Ray Fuentes conference interview](#podcasts-and-interviews).
- **ETHGlobal New York and ETH Toronto (2023):** Foundation representation and developer engagement; [event records above](#hackathons-and-judging).

[Structured engagement registry](data/engagement-registry.json)

## Publications

### External publications

- **Nasdaq (2022)** — [The Key to Bringing DeFi to the Masses May Lie in NFTs](https://www.nasdaq.com/articles/the-key-to-bringing-defi-to-the-masses-may-lie-in-nfts): tokenized financial instruments. [Republication](https://xdc.org/articles/the-key-to-bringing-defi-to-the-masses-may-lie-in-nfts).
- **FinTech Magazine (2022)** — [Real-World Use Cases for NFTs in Finance and Trade](https://fintechmagazine.com/digital-payments/opinion-real-world-use-cases-for-nfts-in-finance-and-trade): digital ownership and trade finance.
- **TabbFORUM (2022)** — [Why You Shouldn't Be Afraid of Digitization](https://xdc.org/articles/why-you-shouldnt-be-afraid-of-digitization): financial digitization, coauthored with Billy Sebell (XDC republication).
- **Medium (2022)** — [The Commodification of Data](https://medium.com/@quincyj/the-commodification-of-data-with-the-xdc-network-builditonxdc-b02eedd50b0b): data rights and hybrid networks.

<details>
<summary><strong>Additional technical writing and standards</strong></summary>

- [2025 — The New Frontier of XDC Subnets](https://www.xdc.dev/yourbroquincy/setting-up-xdc-subnets-14de) — private networks and interoperability.
- [2023 — Blockchain, AI and Big Data Analysis](https://www.xdc.dev/yourbroquincy/the-coupled-relationship-between-blockchain-and-ai-and-how-it-changes-big-data-analysis-nbm) — AI and distributed data infrastructure. [XDC Foundation publication](https://xdc.org/articles/the-powerful-relationship-between-blockchain-and-ai).
- [2023 — Creating Markets for Batched Assets](https://www.xdc.dev/yourbroquincy/how-nfts-can-be-batched-creating-new-markets-for-batched-assets-4f7a) — asset consolidation and redemption.
- [2023 — Brokerage DApps and Trade Finance](https://www.xdc.dev/yourbroquincy/how-brokerage-dapp-can-change-trade-finance-on-the-xdc-network-38cj) — institutional trading.
- [2023 — Asset Tokenization for Financial Institutions](https://www.xdc.dev/yourbroquincy/a-conceptualization-on-how-brokersbanks-and-finance-institutions-can-tokenize-assets-on-xdc-2g17) — financial architecture.
- [2023 — Automating Agreements](https://www.xdc.dev/yourbroquincy/automating-agreements-with-the-xdc-network-1ppg) — contract automation and document verification.
- [2023 — Web3 and the Modern Economy](https://xdc.org/articles/web3-and-the-modern-economy-covered-by-quincy-jones) — digital economies.
- [2022 — Delegated Authorities and Notarizing Identities](https://www.xdc.dev/yourbroquincy/delegated-authorities-notarizing-identities-on-the-xdc-network-builditonxdc-49fd) — authorization models.
- [2022 — Access Control with Encrypted NFT Documents](https://medium.com/@quincyj/access-control-with-encrypted-nft-documents-builditonxdc-31cea83e861) — encrypted document access.
- [2022 — Storing and Accessing Private Data](https://xdc.org/articles/storing--accessing-private-data-on-the-blockchain) — token-based access control.
- [2022 — Dividend-Yielding Token Proposal](https://www.xdc.dev/yourbroquincy/a-new-xip-proposal-to-tokenize-dapps-with-dividend-yielding-tokens-on-the-xdc-network-5659) — programmable ownership.
- [2022 — Indexing Layer 2 Networks](https://www.xdc.dev/yourbroquincy/creating-an-index-of-all-layer-2s-on-the-xdc-network-3bgi) — network discovery.
- [2022 — Login Contracts and NFT Credential Tokens](https://xdc.org/articles/login-contracts-and-nft-credential-tokens-builditonxdc) — authentication.
- [2022 — NFT Keys for Multisignature Wallets](https://www.xdc.dev/yourbroquincy/nft-keys-to-manage-multi-sig-wallets-163o) — access and wallet design.

</details>

## Open-Source Contributions

**Merged**

- [DefiLlama #1037](https://github.com/DefiLlama/DefiLlama-Adapters/pull/1037) (2021) — XDC TVL integration.
- [Electric Capital #505](https://github.com/electric-capital/open-dev-data/pull/505) and [#572](https://github.com/electric-capital/open-dev-data/pull/572) (2023) — developer ecosystem taxonomy expansion and maintenance.
- [XDCPay #1](https://github.com/XinFinOrg/XDCPay/pull/1) (2021) — wallet update.

<details>
<summary><strong>Additional submitted contributions</strong> (acceptance not established)</summary>

- [Reown AppKit #542](https://github.com/reown-com/appkit/pull/542) — XDCPay implementation proposal.
- [XDC Improvement Proposal #9](https://github.com/XDC-Community/XIPs.github.io/pull/9) — dividend-yielding token standard.
- [XDC test network #8](https://github.com/XDCFoundation/xdc-testnetwork-leo/pull/8) — genesis and bootnode changes.
- [XDC Foundation XDCPay #9](https://github.com/XDCFoundation/xdc-pay-xdcpay/pull/9) — block explorer URL.
- [MyEtherWallet #3444](https://github.com/MyEtherWallet/MyEtherWallet/issues/3444) — integration proposal.

</details>

## Professional Certifications

Previously earned AWS Associate credentials (historical). [AWS verification](https://aws.amazon.com/verification) · [LinkedIn credential record](https://www.linkedin.com/in/quincy-jones-456b97160/).

| Certification | Validation ID |
|---|---|
| AWS Certified Solutions Architect – Associate | `732WH5TK3BR1QVKJ` |
| AWS Certified Developer – Associate | `ZN1GF04KMMV4QGWH` |
| AWS Certified SysOps Administrator – Associate | `MVQ2S9B2P2411MSB` |

## Historical Engineering Portfolio

[Full public repository inventory](https://github.com/CoinClubQuincy?tab=repositories)

<details>
<summary><strong>Selected historical projects by discipline</strong></summary>

**Cloud and developer tools:** [XDC Python SDK](https://github.com/CoinClubQuincy/XDC_Python_SDK_V1) — developer library; [Private XDC Node Setup](https://github.com/CoinClubQuincy/PrivateXDCNode_SetupScript) — network provisioning; [Web3 REST API](https://github.com/CoinClubQuincy/Web3RestAPI) — archived integration API; [WebApp to XDCPay](https://github.com/CoinClubQuincy/WebApp_to_XDCPay) — wallet integration; [S3 File Document Viewer](https://github.com/CoinClubQuincy/S3_FileDocument_Viewer) — document application; [File Converter](https://github.com/CoinClubQuincy/File_Converter_Package) — processing utilities.

**Identity and security:** [Private Access Token](https://github.com/CoinClubQuincy/PrivateAccessToken) — access tokens; [Login MFA Contract](https://github.com/CoinClubQuincy/LoginMFAContract) — multifactor authentication; [Delegated Authority](https://github.com/CoinClubQuincy/Delegated_Authority) — authorization; [Encrypted NFT Documents](https://github.com/CoinClubQuincy/EncryptedNFT-Documents) — encrypted documents; [Multi-Sig Treasury](https://github.com/CoinClubQuincy/Multi-Sig-Treasury) — treasury tooling; [ContractLedger](https://github.com/CoinClubQuincy/ContractLedger) — contract ledgers; [Non-Financial Smart Contracts](https://github.com/CoinClubQuincy/Non-Financial-SmartContracts) — non-financial applications.

**Financial systems:** [XDC DeFi Instruments](https://github.com/CoinClubQuincy/XDC-Defi-Instruments) — programmable instruments; [XRC-Credit](https://github.com/CoinClubQuincy/XRC-Credit) — credit experiments; [XRC1155 Equities Market](https://github.com/CoinClubQuincy/XRC1155-Equities-Market) — archived tokenized equities; [XRC Dividend Plus](https://github.com/CoinClubQuincy/XRCDividendPlus) — dividends; [XRC Airdrop](https://github.com/CoinClubQuincy/XRC-Airdrop) — distributions; [NFTOTC](https://github.com/CoinClubQuincy/NFTOTC) — OTC trading; [DApp Proxy Swap](https://github.com/CoinClubQuincy/DAppProxySwap) — application swap experiment.

Selected historical projects include prototypes and archived work.

</details>

---

*Professional portfolio · Quarterly review · December 2026*
