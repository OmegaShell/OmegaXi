<p align="center">
  <img src="assets/omega-xi.svg" alt="OmegaXi logo" width="120" />
</p>

<!-- omega-product-overview -->
<h1 align="center">Ω.Ξ — OmegaXi</h1>
<p align="center"><strong>Multi-Blockchain Explorer</strong></p>

OmegaXi is the blockchain exploration layer of OmegaShell, designed to provide a unified interface for browsing, searching and inspecting public blockchain data.

<!-- omega-maturity-v2 -->

## Development at a glance

<img src="https://raw.githubusercontent.com/OmegaShell/.github/main/profile/assets/maturity-6.svg" width="156" alt="MCP — 6/6"/> **MCP · 6/6** — Explorer views callable over MCP

Verified Omega (Chain Commander) returns actual OmegaXi transaction views and explorer links. Deployed OpenScan candidate includes multi-network views, Bitcoin UTXO traversal, documented attribution filters and TRON row-level alerts. Latest UI visual acceptance is pending; not full TronScan parity.

The Omega private plugin 1.7.1 was exercised on 2026-12-29. Native MCP Block Explorer, Address Profile and Market Overview rendered inside ChatGPT; block page filter, address data and live BTC→ETH refresh were verified. Market name-to-symbol fallback was corrected in the Skill, not the underlying API. The explorer engine is unchanged. ChatGPT host/client availability and mobile acceptance are distinct from the live server resource check.

[Connection guide](https://rpcnode.ir/mcp/) · API and UI coverage are network-specific.

**Source strategy:** [OpenScan candidate](https://github.com/OmegaShell/OmegaXi-OpenScan/tree/a8f7501b240b4b1acf996454cf02ebb538c7f808) (MIT); [pinned release manifest](release/current.json). No duplicate engine checkout.

**Next step:** Verify mobile/desktop acceptance and compare actual chain coverage, graph and alert functionality.

**Commercial launch:** separate product-owner acceptance; not certified by this review.

[Six-stage maturity model](https://github.com/OmegaShell#six-stage-product-maturity) · Updated 2026-12-29

<!-- end omega-maturity-v2 -->

## Capabilities & Development Goals

- Address and account exploration
- Transaction and block inspection
- Token and digital asset exploration
- Blockchain search and indexing
- Network-specific data visualization
- Unified access to multiple blockchain networks.

## Ecosystem Integration

OmegaXi is designed to use OmegaPi for blockchain connectivity and provide structured data to OmegaPsi and Omega AI.

## Current Status

Prototype development and evaluation of alternative explorer engines. Supported networks and data accuracy require independent validation.

## Origin & License

The initial OmegaXi interface was forked from the original [RAAKH Explorer](https://github.com/RaakhNet/explorer) prototype developed within the Raakh ecosystem. Mempool, Blockscout, Otterscan, OpenScan, 3xpl and TronScan are separate evaluation references, not integrated features.

[OmegaShell ecosystem](https://github.com/OmegaShell)


<!-- end omega-product-overview -->

## Upstream reference

<details>
<summary>Original RAAKH Explorer documentation (expand)</summary>

# RAAKH Explorer

RAAKH network explorer interface prototype.

Independent explorer interface; verify network endpoint and indexed data before treating it as authoritative.

Published interface: https://soheil.info/explorer/

Repository: https://github.com/RaakhNet/explorer

</details>
