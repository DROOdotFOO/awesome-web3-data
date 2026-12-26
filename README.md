# Awesome Web3 Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Web3 data resources, tools, and APIs for blockchain developers, researchers, and analysts.

<img src="./media/Logo-light-background-0.png" alt="axol-io" width="200" height="auto">

## Contents

- [Analytics & Visualization Tools](#analytics--visualization-tools)
  - [Block Explorers](#block-explorers)
  - [Dashboards & Portfolio Trackers](#dashboards--portfolio-trackers)
  - [Data Visualization & Exploration](#data-visualization--exploration)
  - [Market Intelligence & Analysis](#market-intelligence--analysis)
- [Blockchain Oracles](#blockchain-oracles)
- [Data Providers](#data-providers)
- [ETL Tools](#etl-tools)
- [Indexers](#indexers)
- [Infrastructure](#infrastructure)
  - [Load Balancers](#load-balancers)
- [NFT Data Providers](#nft-data-providers)
- [RPC Providers](#rpc-providers)
- [SDKs and Libraries](#sdks-and-libraries)

## Analytics & Visualization Tools

### Block Explorers

- [Beaconcha.in](https://beaconcha.in/) - ETH Beacon Chain explorer, insights, and analytics platform.
- [Bitquery](https://bitquery.io/) - Multi-dimensional analytics with tracing for transaction flows.
- [BlobScan](https://blobscan.com/) - Blob transaction explorer (ETH main and testnets).
- [Blockchair](https://blockchair.com/) - Multi-chain explorer supporting Bitcoin, ETH, and 40+ blockchains with advanced search and filtering.
- [Blockscout](https://blockscout.com/) - Open-source blockchain explorer for ETH and EVM-based networks.
- [BscScan](https://bscscan.com/) - Binance Smart Chain block explorer.
- [checktxid](https://checktxid.com/) - Plain-English status for any transaction ID on 50+ networks (auto-detects the chain), plus a free JSON API.
- [Etherscan](https://etherscan.io/) - ETH block explorer and analytics platform.
- [mempool.space](https://mempool.space/) - Open-source Bitcoin mempool visualizer and block explorer with REST and WebSocket APIs.
- [Mintscan](https://mintscan.io) - Cosmos ecosystem explorer.
- [PolygonScan](https://polygonscan.com/) - Polygon block explorer.
- [XRPL.to](https://xrpl.to/) - XRP Ledger token explorer: prices, holders, DEX and AMM trades, NFTs and accounts, with a free REST and WebSocket API.

### Dashboards & Portfolio Trackers

- [DeBank](https://debank.com/) - Multi-chain portfolio tracker with DeFi analytics and protocol breakdowns.
- [Dune Analytics](https://dune.com/) - Community-powered crypto analytics with SQL queries and dashboards.
- [ETFi](https://etfi.xyz/) - Market intelligence terminal for tokenized stocks, ETFs, and RWAs comparing live prices, venue spreads, basis, and issuer coverage across on-chain venues.
- [Pharos](https://pharos.watch/) - Stablecoin analytics dashboard tracking supply, peg stability, liquidity, reserves, yield, and risk signals.
- [Rotki](https://rotki.com/) - Privacy-preserving, open-source portfolio tracker and analytics tool.
- [TrueHold](https://www.truehold.xyz/) - Multi-chain portfolio tracker that reads wallets by public address, exchanges via read-only API keys, and Hyperliquid and Lighter perp positions.
- [Zapper](https://zapper.xyz/) - Multi-chain dashboard for DeFi portfolio management and yield farming optimization.
- [Zerion](https://zerion.io/) - DeFi portfolio manager with real-time analytics and cross-chain insights.

### Data Visualization & Exploration

- [Allium](https://www.allium.so/) - Accurate, fast, simple blockchain data.
- [Bloopa](https://bloopa.net) - Live bubble chart of the top 1,000 crypto assets using CoinGecko data, with token unlock and staking views.
- [Bubble Maps](https://bubblemaps.io/) - Interactive maps for exploring blockchain data.
- [Chainbase](https://chainbase.com/) - SQL-based multi-chain data platform with APIs for building analytics.
- [Cielo Finance](https://cielo.finance/) - On-chain activity tracker and breakout wallet discovery.
- [DefiLlama](https://defillama.com/) - Open DeFi TVL aggregator with customizable charts, metrics, and protocol comparisons.
- [ETH Gas Tracker](https://www.ethgastracker.com/network/mainnet) - Real-time ETH gas prices and historical analytics.
- [Formo](https://formo.so/) - Product and onchain analytics for Web3 apps, including funnels, retention, revenue, and wallet profiles, with a read-only MCP interface.
- [L2BEAT](https://l2beat.com/layer2s/summary) - ETH L2 analytics and risk assessments for rollups and bridges.
- [Map of Zones](https://mapofzones.com/home) - Analytics platform for the Cosmos ecosystem.
- [Token Terminal](https://tokenterminal.com/) - Financial metrics and charts for crypto protocols and applications.

### Market Intelligence & Analysis

- [AssetFeed](https://assetfeed.com/mcp) - Tracks what finance and crypto sources say about assets, with market data for crypto, stocks, ETFs, forex and commodities through a remote MCP server.
- [BTCMox Funding Rates](https://www.btcmox.com/funding-rates/) - Compares perpetual funding intervals and models spot and perpetual cash flows after costs.
- [Chain Almanac](https://chainalmanac.com/) - Hourly measurements of perp funding on Hyperliquid, Binance and Bybit and of USDC bridge costs across 10 chains, with CSV downloads.
- [ClearTrace](https://cleartracedata.com/) - Free DEX execution-quality benchmarks (slippage, revert rates, MEV sandwich exposure) and volume attribution across ETH, Base, Arbitrum, and Optimism, with a keyless API and open dataset.
- [CryptoKeyhole](https://cryptokeyhole.com/) - On-chain and market analytics for BTC, ETH and more, with a keyless API and on-chain metrics calculated from its own full nodes.
- [CryptoPanic](https://cryptopanic.com/) - News aggregator with real-time updates, sentiment analysis, and market impact tracking.
- [DappRadar](https://dappradar.com/) - Dapp discovery and analytics with DeFi tracking and user activity metrics.
- [Dexpion Open Data](https://github.com/alicaneroglu0-bot/dexpion-open-data) - Weekly CSV of measured 4h / 24h / 72h price and liquidity outcomes of new DEX tokens on Solana, BSC, Base and ETH, without token names or addresses (CC BY 4.0).
- [DexTrading](https://dextrading.com/) - Ranks Solana, BNB Chain, Base and ETH traders by realised profit, shows which narratives money is moving into, and serves both through a remote MCP server.
- [FreezeRadar](https://freezeradar.com/developers) - Issuer blacklist, sanctions, and live freeze/release data for USDT, USDC, and PAXG on ETH, Base, Arbitrum, Optimism, Avalanche, Tron, BSC, Polygon, and Solana, via a public API and events feed.
- [Glassnode](https://glassnode.com/) - On-chain market intelligence for digital assets.
- [GMGN](https://gmgn.ai/about) - Meme-coin discovery platform. Also, check out [the bots](https://docs.gmgn.ai/index).
- [Hyperliquid Whale Radar CLI](https://github.com/pjrpjr/hyperliquid-whale-radar-cli) - Open-source, zero-dependency Python CLI that queries live Hyperliquid Mainnet top-PnL whale accounts, real-time open perpetual positions, and proportional position sizing.
- [HyperPodium](https://hyperpodium.xyz/) - Analytics for Hyperliquid traders, bots and market makers, with a leaderboard that weighs each record's return against its worst drop and a read API.
- [KrushBet Withdrawal Fee Datasets](https://krushbet.com/research/crypto-casino-withdrawal-fees/) - Open CC BY 4.0 CSV and JSON datasets tracking fixed ETH, ERC-20, TRC-20, Solana, and Litecoin withdrawal fees and supported cashier networks.
- [LlamaRisk](https://portal.llamarisk.com/) - DeFi risk management platform with dashboards.
- [Messari](https://messari.io/) - Market intelligence with research, metrics, and visualization tools.
- [Nansen](https://www.nansen.ai/) - Blockchain analytics with wallet labels and insights.
- [PandaMetrics](https://pandametrics.xyz/) - Blockchain data analytics platform.
- [PNL](https://pnl.social/docs) - Hyperliquid and Solana memecoin traders by name: rank, open positions, token calls, and which named traders are long or short a market, over a REST API and a remote MCP server.
- [Rated Network](https://www.rated.network/) - Insights on blockchain networks, focusing on validator performance.
- [Rekt News](https://rekt.news/) - Analysis and reports on DeFi hacks, scams, and exploits.
- [RWA.xyz](https://rwa.xyz/) - Data platform for tokenized real-world assets, stablecoins, and on-chain treasuries.
- [Sentora](https://sentora.com/) - Crypto analytics platform with ML-driven signals.
- [TickCadence](https://tickcadence.com/) - Crypto catalyst calendar and market intelligence hub tracking token unlocks, US macro releases, exchange listings, daily market briefs, and CEX fee comparisons.
- [TrikalD](https://trikaldai.com/) - On-chain market alerts with a public ledger where each alert is graded within 24 hours.
- [web3coverage open data](https://github.com/web3coverage/web3-open-data) - Open CSV datasets: monthly Web3 hiring index and Korean exchange listings with post-listing price moves, CC BY 4.0.
- [X-RAY](https://x-ray.me/) - Pages of Web3 organisations: who controls each one, where its capital sits and where it stands with regulators, every fact with its source.

## Blockchain Oracles

- [API3](https://api3.org/) - First-party oracle solution for smart contracts.
- [Band Protocol](https://bandprotocol.com/) - Cross-chain data oracle for Web3.
- [Blocksense](https://blocksense.network/) - The zk rollup for programmable oracles.
- [Chainlink](https://chain.link/) - Decentralized oracle network for smart contracts with price feeds and off-chain data.
- [DIA](https://diadata.org/) - Open-source, multi-chain oracle platform with customizable data feeds.
- [Pyth Network](https://pyth.network/) - High-frequency, low-latency price feeds from first-party data providers.
- [RedStone](https://redstone.finance/) - Modular oracle with push and pull models for efficient data delivery.
- [SEDA](https://seda.xyz/) - Cross-chain oracle connecting any network with millions of feeds.
- [Tellor](https://tellor.io/) - Decentralized oracle for off-chain data on ETH.
- [UMA](https://umaproject.org/) - Optimistic oracle for DeFi applications.

## Data Providers

- [Bitculator](https://bitculator.com/en/crypto-api) - Crypto market data API with prices, OHLCV history, indicators and the Fear & Greed index, over REST and MCP.
- [Bitpont](https://www.bitpont.com/developers/api-reference/) - REST API for paginated EVM wallet balances with token addresses, decimals, raw amounts and USD estimates where available.
- [BlockVectra](https://docs.blockvectra.com/en/api/data/) - Indexed EVM data API for transactions and ERC-20 transfers, with a TypeScript SDK.
- [Cabal Hunter](https://cabal-hunter.com/docs) - Solana memecoin holder-structure API and MCP server covering launch-window buyers, shared funding wallets, deployer launch history and KOL wallet networks.
- [ChainHandbook Stablecoin Data](https://github.com/dessi877/stablecoin-data) - Monthly stablecoin supply dataset (total supply, top coins by backing mechanism, supply by chain, monthly history) as CSV under CC BY 4.0, rebuilt from DefiLlama by GitHub Actions.
- [Chord](https://getchord.xyz/docs/build/) - DEX swap index for ETH, Base, Arbitrum, BNB Chain, Avalanche, Monad, Arc, Robinhood Chain, and Solana, with a keyless REST API and WebSocket for trades, candles, token stats, and wallet PnL.
- [CoinPaprika](https://docs.coinpaprika.com/) - Crypto market data API for 12,000+ coins and 350+ exchanges: prices, tickers, markets and OHLCV history, plus a hosted MCP server.
- [CoinXview](https://coinxview.com/free-crypto-api) - Keyless REST API with volume-weighted prices from 22 exchanges for 1,200+ coins, OHLC history, a Fear & Greed index and a 0-100 per-coin risk score.
- [Covalent](https://www.covalenthq.com/) - Historical datasets, Covalent Unified API: [goldrush API](https://goldrush.dev/).
- [DeFi Incident Tracker](https://defisafetytools.com/incidents/) - Open dataset of DeFi security incidents and exploits: per-incident source links and loss figures, JSON/CSV downloads, weekly updates, Zenodo DOI. [GitHub](https://github.com/shmk586/defi-incident-tracker).
- [DexPaprika](https://docs.dexpaprika.com/introduction) - DEX data API for pools, tokens, swaps and OHLCV across 35 chains, with SSE price streams and a hosted MCP server.
- [Femtos](https://femtos.xyz/) - Hyperliquid data API for HyperCore, HyperEVM and Elysium over REST, WebSocket, a Hyperliquid-compatible endpoint and a hosted MCP server.
- [Hydromancer](https://hydromancer.xyz/) - Hyperliquid data API with REST and WebSocket access to fills, positions, liquidations and L2/L4 order books, plus a free historical archive (Reservoir).
- [IsMarketUp](https://ismarketup.com/climate/embed) - Daily crypto market index from -4 to +4, with its full history in JSON and CSV over a keyless API, and an MCP server.
- [LASIIMOV Rug Check](https://lasiimov.com/developers) - Keyless JSON API with a 0-100 rug-risk score and its reasons for memecoins on Solana, Base, BNB Chain and ETH, plus a daily memecoin crash dataset in CSV.
- [MadeOnSol](https://madeonsol.com/api-docs) - REST and WebSocket APIs for wallet activity, token deployer history, and DEX trades on Solana and Robinhood Chain.
- [Melega Space](https://www.melega.space/developers) - Public beta read API with project discovery and DEX market observations.
- [Monero Merchant Index](https://github.com/benwalton34533-cpu/monero-merchant-index) - Daily open dataset (CSV/JSON, CC BY 4.0) of businesses that accept Monero (XMR), with KYC policy, Tor address and uptime fields, plus a free JSON API.
- [Moralis](https://moralis.io/) - Web3 development platform with comprehensive data APIs for various blockchains.
- [Resolution Watch](https://dash.polym.uk/llms.txt) - Keyless JSON files on Polymarket and its UMA oracle on Polygon: live disputes, reversal rates by category, rule notices, and order flow concentration per market.
- [Scavenger Security Labs](https://api.leanupjs.org/docs) - Read-only EVM (ETH, Base, BSC, Arbitrum) bytecode/EIP-3009 hook inspection and Solana SPL token concentration risk API over x402 Base USDC and hosted MCP.
- [Sharpe](https://www.sharpe.ai/docs/api-reference) - Crypto market data API for funding rates, futures, options, arbitrage, narratives, ecosystems, news, and exchange listings.
- [SolPulseData](https://solpulsedata.duckdns.org/) - Pay-per-call x402 data API for BTC, ETH, SOL and LINK prices, support/resistance levels and DEX spreads, plus gas costs and token checks, payable in USDC on Base, Solana, Polygon and Arbitrum.
- [Space and Time](https://spaceandtime.io/) - Decentralized data warehouse with ZK-based Proof-of-SQL for verifiable queries.
- [Tickerz](https://tickerz.com/docs) - Daily on-chain activity indexes (pump.fun launches on Solana, x402 paid calls on Base) with a free JSON API and an MCP server.
- [TraderMarketCap](https://tradermarketcap.com/api) - Crypto market data API with prices, market caps and 24h volume for the top 500 or so coins, each market linked to its public source, over keyless REST and a hosted MCP server.
- [TxGuard](https://txguard.aiutino-sfida.workers.dev) - Pre-sign transaction simulation, EIP-712 signature screening, and token/address risk data API across Ethereum, Base, Arbitrum, Optimism, Polygon, BSC, and Solana, with free keyless REST/MCP checks and pay-per-call x402 forensic reports in USDC on Base with EIP-191 signed verdicts ([GitHub](https://github.com/idioma/txguard)).

## ETL Tools

- [Blockchain ETL](https://github.com/blockchain-etl/blockchain-etl-common) - ETL tools for various blockchains.
- [Cryo](https://github.com/paradigmxyz/cryo) - High-performance blockchain data extraction tool supporting various blockchains.
- [Ethereum ETL](https://github.com/blockchain-etl/ethereum-etl) - Python scripts for ETL jobs on ETH data, including blocks, transactions, and tokens.
- [Squid](https://github.com/subsquid/squid-sdk) - TypeScript ETL toolkit for blockchain data.

## Indexers

- [Envio](https://envio.dev/) - High-performance blockchain indexer with HyperSync engine for multi-chain data.
- [Goldsky](https://goldsky.com/) - Subgraph-compatible indexer with Mirror for streaming blockchain data to your database.
- [goteth](https://github.com/migalabs/goteth) - ETH indexer written in Go, designed for scalability.
- [Indexed](https://www.indexed.xyz/) - Public, decoded crypto datasets. Updated every 10 mins.
- [Kong](https://github.com/yearn/kong) - Real-time and historical EVM indexer.
- [nuthatch](https://github.com/nuthatch-org/nuthatch) - Self-hosted EVM indexer that turns a contract's event history into local SQL, served over HTTP and MCP.
- [Ponder](https://ponder.sh) - End-to-end type safe EVM indexer based on Viem.
- [Reth Indexer](https://github.com/joshstevens19/reth-indexer) - Indexer which reads directly from the reth database.
- [rindexer](https://rindexer.xyz/) - High-performance ETH indexer written in Rust.
- [Shovel](https://github.com/indexsupply/shovel) - A simple, config-based ETH to Postgres indexer.
- [Subquery](https://subquery.network/) - Multi-chain blockchain data indexer with GraphQL APIs.
- [The Graph](https://thegraph.com/) - Decentralized protocol for indexing and querying blockchain data with GraphQL APIs.
- [TrueBlocks](https://trueblocks.io/) - Open-source ETH indexer and API for detailed blockchain data analysis.

## Infrastructure

- [Chain.Love](https://www.chain.love/) - Open-source directory for discovering and comparing Web3 infrastructure providers across multiple networks.
- [Checkpoint Sync Endpoints](https://eth-clients.github.io/checkpoint-sync-endpoints/) - Collection of checkpoint sync endpoints for ETH clients.
- [Client Diversity](https://clientdiversity.org/) - Initiative to promote diversity among ETH clients.
- [ETH Nodes](https://ethereumnodes.com/) - Comprehensive list of ETH nodes for developers and researchers.
- [EthSeer](https://ethseer.io/?network=mainnet) - ETH Beacon Chain explorer providing real-time block production information.
- [Etherscan Node Tracker](https://etherscan.io/nodetracker) - Tool for tracking ETH nodes and their performance.
- [EthSunshine](https://ethsunshine.com/) - ETH node monitoring and analytics platform.
- [Lido VANOM](https://app.hex.tech/8dedcd99-17f4-49d8-944e-4857a355b90a/app/3f7d6967-3ef6-4e69-8f7b-d02d903f045b/latest?ref=blog.lido.fi) - [LidoDAO](https://lido.fi/)'s Quarterly Validator Node Operator Monitoring ('VANOM') report.
- [Mevboost.pics](https://mevboost.pics/) - MEV-Boost dashboard showing mev-boost flow data across Builders, Relays, and Validators.
- [NodeWatch](https://nodewatch.io/) - Monitoring tool for ETH nodes, providing real-time data and alerts.
- [Rollup.wtf](https://rollup.wtf/) - Realtime data for Rollups and Blobs.
- [StakeWise Helm charts](https://github.com/stakewise/helm-charts) - Charts for deploying different infrastructure components on Kubernetes.

### Load Balancers

- [blutgang](https://github.com/rainshowerLabs/blutgang) - The wd40 of ETH load balancers.
- [dshackle](https://github.com/emeraldpay/dshackle) - Fault tolerant load balancer for ETH and BTC APIs.
- [erpc](https://github.com/erpc/erpc) - Embedded RPC.
- [nexus](https://github.com/whats-good/nexus) - Load balancing blockchain RPC reverse proxy in TypeScript. [Rust implementation](https://github.com/whats-good/rpc-gateway) W.I.P.
- [RouteMesh](https://routeme.sh/) - Intelligent RPC routing and load balancing across multiple providers.

## NFT Data Providers

- [Alchemy NFT API](https://www.alchemy.com/nft-api) - NFT data API, features ownership verification and metadata enrichment.
- [Moralis NFT API](https://moralis.io/api/nft/) - NFT data API, advanced features rarity scores and transfer alerts.
- [OpenSea API](https://docs.opensea.io/reference/api-overview) - NFT data API, including sales, listings, and metadata.
- [PunkPrice](https://punkprice.com/data) - Daily CryptoPunks floor in ETH since 2017, replayed from the marketplace contract, with free CSV, JSON and API downloads (CC BY 4.0).
- [Rarify](https://rarifylabs.com/) - NFT infrastructure and data API.

## RPC Providers

- [Alchemy](https://www.alchemy.com/) - Blockchain development platform with APIs, SDKs, and node infrastructure.
- [Ankr](https://www.ankr.com) - Web3 API provider with a free tier. Supports Web3 login and payments for the lower tier plan.
- [Carbium](https://carbium.sh/) - Solana RPC, DAS, WebSocket, Yellowstone gRPC and webhooks, plus a quote API and router; free tier available.
- [Chainstack](https://chainstack.com) - Web3 APIs including IPFS access and Subgraphs hosting.
- [dRPC](https://drpc.org/) - Decentralized RPC network with multi-provider aggregation and flat-rate pricing.
- [Flashbots](https://protect.flashbots.net/) - Protect RPC endpoint for MEV-protected ETH transactions.
- [Helius](https://www.helius.dev/) - Solana RPC & API platform providing comprehensive infrastructure, NFT APIs and transaction APIs.
- [Holosol](https://holosol.xyz/) - Solana and 13 EVM chains' RPC paid per call over x402 (USDC or SOL), no API key or account, with a hosted MCP server.
- [Infura](https://infura.io/) - ETH and IPFS APIs and developer tools for scalable dApp infrastructure.
- [Lava Network](https://gateway.lavanet.xyz/chains) - Decentralized RPC provider network supporting various blockchains.
- [Nano.to](https://docs.nano.to/rpc) - Public Nano (XNO) node RPC: account balances and history, blocks and receivable funds, usable without a key.
- [node101](https://node101.io/en/rpc) - Managed RPC for 101+ networks on shared, single-network and dedicated plans, with a free tier and pay-as-you-go.
- [OnFinality](https://onfinality.io/) - Blockchain infrastructure platform providing reliable multichain RPC APIs, dedicated nodes, indexing services, staking and validator infrastructure, and network prototyping tools across 130+ blockchain networks.
- [OrbitFlare](https://orbitflare.com/) - Solana RPC with Yellowstone gRPC, Jetstream and Shredstream streaming, plus BNB Chain, Polygon and Robinhood Chain RPC; free tier available.
- [QuickNode](https://www.quicknode.com/) - Multi-chain node infrastructure for Web3 developers.
- [Skip Protocol](https://docs.skip.build/connect/developers/providers) - RPC provider offering access to various blockchain networks.
- [SolidRPC](https://solidrpc.io/) - Managed EVM JSON-RPC service with archive data, tracing, and automatic failover behind one endpoint.
- [Triton One](https://triton.one/) - High-performance RPC solutions for Solana, Sui, and other blockchains with dedicated infrastructure.

## SDKs and Libraries

- [Anchor](https://www.anchor-lang.com/) - Framework for Solana smart contract development in Rust.
- [BlazePhoenix SDK](https://github.com/blazephoenixxyz-crypto/SDK) - MIT-licensed TypeScript SDK that reads DEX aggregator quotes from the on-chain Quoter contract through the user's own RPC on Base, ETH, Optimism, Arbitrum and Robinhood Chain.
- [ethers.js](https://docs.ethers.io/) - Complete ETH library and wallet implementation in JavaScript.
- [Foundry](https://book.getfoundry.sh/) - Modern EVM smart contract development toolchain via CLI and Solidity scripts.
- [Hardhat](https://hardhat.org/) - ETH development environment for professionals.
- [Multiproof](https://github.com/stakewise/multiproof) - Python library for generating Merkle trees and proofs, fully compatible with OpenZeppelin contracts.
- [Siebly Hyperliquid SDK](https://github.com/sieblyio/hyperliquid-api) - Open-source TypeScript SDK for the Hyperliquid API, with REST and WebSocket clients for candles, funding history, order books, fills and account state.
- [Tenderly](https://tenderly.co/) - Smart contract debugging, simulation, and real-time monitoring with transaction tracing.
- [thirdweb](https://thirdweb.com/) - Full-stack Web3 SDK with prebuilt contracts, wallet infrastructure, and frontend SDKs.
- [Viem](https://github.com/wevm/viem) - Modern modular TypeScript interface for ETH.
- [Wagmi](https://github.com/wevm/wagmi) - React hooks and utilities for ETH apps. Based on Viem.
- [web3.js](https://web3js.readthedocs.io/) - ETH JavaScript API for interacting with ETH nodes.
- [web3.py](https://web3py.readthedocs.io/) - Python library for interacting with ETH, suitable for data analysis.

## Contributing

Your contributions are always welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, axol.io has waived all copyright and related or neighboring rights to this work

Wow reader, you made it to the end! Not enough resources?

Dive Deeper with [@anettrolikova's](https://github.com/anettrolikova) massive [Crypto repo](https://github.com/anettrolikova/Crypto)
