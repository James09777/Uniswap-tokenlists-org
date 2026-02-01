# Uniswap-tokenlists-org
Purpose:
This project powers tokenlists.org, a website that provides a central place to discover and explore curated token lists published by various projects (such as CoinGecko, CoinMarketCap, community initiatives, or DeFi platforms).

The idea is to make it easier for developers, traders, and DeFi interfaces to find, compare, and trust token lists that follow the Uniswap Token Lists standard.

Key Points:

Token lists are JSON files that describe ERC-20 tokens (including metadata like address, symbol, decimals, logo URI, tags, etc.) and must follow a JSON schema defined in the Uniswap Token Lists spec.

tokenlists.org acts as a directory and browser UI for these lists.

The repository contains the codebase for the list browser — typically a React (Create React App) project — that lets users view lists, see metadata, and access list URLs.

This site makes it easier for dApps (including Uniswap’s own interface) and users to import reliable token lists for token selection, filtering, and discovery.

Usage & Contribution:

Developers can clone the repo and run the site locally (e.g., with yarn start) to contribute or test changes.

The project typically includes a configuration of featured lists (often in a JSON file) that the UI fetches and shows on the website.

Why It Matters:
Token lists help standardize how tokens are discovered and displayed across DeFi interfaces — reducing reliance on a single default list and enabling a more community-driven and decentralized ecosystem for token metadata.
