# Awesome-L402

A curated list of awesome things related to L402 ⚡

Try our Interactive [L402 Notebook](https://colab.research.google.com/drive/1MLZy1g6-lFqbRAfFOxR14PZ3b36sYr1r) 

## Table of Contents

<!-- MarkdownTOC depth=4 -->

- [Awesome-L402](#awesome-l402)
  - [Table of Contents](#table-of-contents)
  - [Protocol](#protocol)
  - [Libraries](#libraries)
  - [Projects](#projects)
  - [Tools](#tools)
  - [Companies](#companies)
  - [Contribute](#contribute)
  - [License](#license)

<!-- /MarkdownTOC -->

<a name="protocol" />

## Protocol

The [L402 protocol](https://l402.org), created by [Lightning Labs](https://lightning.engineering), serves as a framework, facilitating service providers in securing their services with a payment gateway.

This setup allows clients to seamlessly transact and gain access to the respective resources. Essentially, it bridges the gap between payment requirements and resource accessibility, streamlining the process for both service providers and their customers.

When a client requests a resource without a valid access token, the server responds with an incomplete token and a Lightning Network invoice for payment. Once the client pays the invoice and obtains a proof of payment, they combine this with the incomplete token to create a valid access token. This complete token, when presented in a subsequent request, is independently verified by the server, confirming the payment and granting access without needing external validation.


- [L402 Homepage](https://l402.org/) - L402 Guides & Resources
- [L402 spec](https://github.com/lightninglabs/L402) - The L402 protocol specification.
- [L402 Notebook](https://colab.research.google.com/drive/1MLZy1g6-lFqbRAfFOxR14PZ3b36sYr1r) - Interactive python notebook starting with basics up to setting up an L402 server & client. 
- [L420 playground](https://lsat-playground.bucko.vercel.app) - An interactive playground to learn and understand the workings of the protocol.
- [L402 Builder's guide quick start](https://docs.lightning.engineering/the-lightning-network/l402) - LL Builder's guide L402 documentation.
- [L402 Builder's guide spec](https://docs.lightning.engineering/the-lightning-network/l402/protocol-specification) LL Builder's guide protocl spec.
- [Building Paid APIs with Bitcoin](https://www.youtube.com/watch?v=PauSnLTu0BQ) - **Video** Quick overview of the architecture of an L402 by Hannah Rosenberg
- [Implementing L402 in Flask for Core Lightning](https://www.youtube.com/watch?v=MmEg160QtnE) - **Video** By [Base58](https://github.com/base58btc)

The following list will provide you with detailed insights and resources to enhance your understanding of Macaroons and the Lightning Network, the core technologies underpinning the L402 protocol.

- [Lightning network 101](https://docs.lightning.engineering/the-lightning-network/overview) - Learn how the Lightning Network functions.
- [Lightning network spec](https://github.com/lightning/bolts) - BOLT: Basis of Lightning Technology (Lightning Network Specifications)
- [Macaroons: minting and verification](https://github.com/lightninglabs/L402/blob/master/macaroons.md) - Macaroon component in the L402.
- [Macaroons: Cookies with Contextual Caveats for Decentralized Authorization in the Cloud](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/) - The Research publication introducing Macaroons.
- [Macaroons Overview](https://www.youtube.com/watch?v=CGBZO5n_SUg) - **Video** Talk given at Mozilla by Úlfar Erlingsson
- [Macaroons Escalated Quickly](https://fly.io/blog/macaroons-escalated-quickly/) **Blog** How [Fly.io](fly.io) uses macaroons in their infrastructure. 

<a name="libraries" />

## Libraries

| Name                                                                        | Language   | Overview                                                                                     |
| --------------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------- |
| [Fewsats/l402-python](https://github.com/Fewsats/L402-python)               | python     | L402 client and server library for python projects                                           |
| [aperture/lsat](https://github.com/lightninglabs/aperture/tree/master/lsat) | Go         | L402 package used in the Reverse Proxy                                                       |
| [LangChainBitcoin](LangChainBitcoin)                                        | python     | AI tools for giving LangChain agents access to Bitcoin and the ability to traverse L402 APIs |
| [alby-tools](https://github.com/getAlby/js-lightning-tools)                 | typescript | Collection of helpful building blocks and tools to develop Bitcoin Lightning web apps        |
| [lsat-js](https://github.com/Tierion/lsat-js)                               | javascript | A javascript library for working with L402                                                   |
| [l402-ts](https://github.com/sulusolutions/l402-ts)                         | typescript | A client library for working with L402                                                       |
| [gol402](https://github.com/sulusolutions/gol402)                           | golang     | A client library for working with L402                                                       |
| [l402-toolkit](https://github.com/EricRHadley/l402-toolkit)                 | javascript | Server-side L402 module and agent discovery patterns for Node.js. Stateless verification, per-resource caveats, one dependency |
| [Routeweiler](https://github.com/nikoSchoinas/routeweiler-python-sdk)       | python     | Agent micropayment client with native L402/BOLT-11 support. Handles policy, budgeting, traces|


<a name="projects" />

## Projects

- [Pillbox](https://github.com/Fewsats/pillbox/) - A tool for managing L402 credentials and accessing L402 paywalled endpoints.
- [n8n node](https://github.com/getAlby/n8n-nodes-l402-request) - Node to integrate L402 payments in n8n workflow platform. By Alby.
- [matador](https://github.com/Kodylow/matador) - An "API reverse proxy" using L402.
- [bitcoinsearch Chat](https://chat.bitcoinsearch.xyz) - ChatGPT-like application designed to help you learn about bitcoin technology and its history.
- L402 Shield - Example of an API to access Bitcoin blockchain data paywalled with the L402 protocol. [Live demo](https://l402.starknetonbitcoin.com/) - [L402 Backend in Rust](https://github.com/AbdelStark/l402-server-example-rs) - [L402 Frontend using Nextjs / React](https://github.com/AbdelStark/l402-shield)
- [Maximum Sats](https://maximumsats.com) - L402-paywalled AI API (text and image generation) built on Cloudflare Workers with LNbits. Includes developer tutorials for building L402 services.
- [l402.directory](https://l402.directory) - Service registry for L402 APIs. Health-checked, payment-verified listings (listing requires paying an L402 invoice). Machine-readable discovery at GET /api.
- [Lightning Memory](https://github.com/singularityjason/lightning-memory) - Decentralized agent memory for the Lightning economy. Vendor reputation, spending anomaly detection, Nostr identity (BIP-340), L402 payment gateway for agent-to-agent knowledge markets. MCP native.
- [Satring](https://satring.com) - L402 service directory. Browse, search, and rate Lightning-paywalled APIs. Free JSON API for agent discovery, L402-gated submissions. [Source](https://github.com/toadlyBroodle/satring).
- [Hyperdope](https://hyperdope.com) - L402-gated video streaming. 10 sats per video, HLS with token-authenticated segments, no user accounts. Mainnet.
- [BAN France Address Validation](https://l402-ban-api.onrender.com)
- [Healthcare Context Extraction](https://l402-health-ctx.onrender.com) - Extract structured clinical context (patient, encounters, medications, diagnoses, alerts, timeline) from French/EU healthcare documents: CDA r2, HL7 v2.x, FHIR R4, PDF. 10 sats per request. [Source](https://github.com/fredericsuretat/l402-health-ctx). - French address validation & geocoding (Base Adresse Nationale). 5 sats per request, agent discovery manifest at `/.well-known/l402.json`. [Source](https://github.com/fredericsuretat/l402-ban-api).
- [sparkbtcbot-skill](https://github.com/echennells/sparkbtcbot-skill) - Agent wallet skill for the Spark Bitcoin L2. Gives agents a way to pay through L402 paywalls and reach gated APIs. Ships as an agent skill file and npm package.
- [The Ark AI](https://arknode.ai) - 120+ AI services payable via Lightning L402 — research, summarize, translate, code gen, image gen, document gen. Built with LNbits in Nairobi, Kenya.
- [Satsback](https://satsback.com) - Bitcoin cashback for AI agents. Browse 25,000+ online retailers, generate affiliate-tracked links, and earn sats on purchases, paid straight to a Lightning address. Registration is a standard L402 dance (21 sats), no signup and no API keys; MCP server included. [Agent discovery](https://satsback.com/.well-known/agents.json).
- [Lampo](https://lampo.run) - Public pi402 seller: OpenAI-compatible LLM inference (Kimi, GLM, DeepSeek) paid per token over L402 or MPP with prepaid token bundles, no account or API key. Built on Aperture, Lightmeter and Wavelength. [Source](https://github.com/lamporun/lampo).

<a name="tools" />

## Tools

- [Aperture](https://github.com/lightninglabs/aperture) - HTTP 402 reverse proxy that supports proxying requests for gRPC (HTTP/2) and REST (HTTP/1 and HTTP/2) backends using the L402 
- [boltwall](https://github.com/tierion/boltwall) - Bitcoin Lightning paywall and authentication using L402s. Built with LND, Nodejs, and Typescript.
- [Alby](https://getalby.com) - Bitcoin wallet with L402 support
- [LSAT-middleware](https://github.com/getAlby/lsat-middleware) - A Golang middleware library for the Gin and Echo frameworks, enabling Bitcoin Lightning paywalls and authentication via the L402 protocol.
- [l402_middleware](https://github.com/DhananjayPurohit/l402_middleware) - A rust middleware library, enabling Bitcoin Lightning paywalls and authentication via the L402 protocol.
- [Lightning Enable MCP](https://github.com/refined-element/lightning-enable-mcp) - Open-source (MIT) MCP server giving AI agents Lightning payment abilities: pay invoices, access L402-protected APIs, and mint/verify L402 challenges as a producer. .NET and Python builds; works with Strike, LND, and NWC wallets.
- [l402-bridge](https://github.com/lamporun/l402-bridge) - Local OpenAI-compatible proxy that lets any tool (OpenClaw, Aider, Cline, Open WebUI, scripts) pay L402 inference sellers from any Nostr Wallet Connect wallet, with per-payment and daily limits. MIT, built on aperture-client.
- [ngx-l402](https://github.com/ngx-l402/ngx-l402) - nginx module that puts a self-hosted, non-custodial L402 paywall in front of any HTTP API or MCP server. Accepts Cashu ecash and prices each HTTP endpoint and MCP tool separately.

<a name="companies" />

## Companies

- [Lightning Labs](https://lightning.engineering) - Lightning network infrastructure. Created L402 and has been running services supporting (Loop/Pool) the protocol since 2020.
- [Fewsats](https://www.fewsats/com) - *PR incoming.*
- [Sulu](https://www.sulu.sh) - API Monetization with L402.
- [Open Agents](https://openagents.com) - An open platform for AI agents, built in public from scratch.
- [Unleashed](https://unleashed.chat) - One button to deploy your own chat.
- [OrdinalsBot](https://ordinalsbot.com/) - Inscriptions in Bitcoin with L402.


<a name="contribute" />

## Contribute

Contributions are not only allowed but welcomed!

Feel free to open a PR adding a new entry or section to the repository.

<a name="license" />

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
