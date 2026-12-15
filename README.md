# The Manings on ABX FS: starter kit

The Manings are 1,337 CC0 pixel characters by Maning, fully onchain on Ethereum
(contract `0xb57f168a86bf9e32dcb273b5dd1319674219e018`).

This repo turns them into plain files anyone (or any AI agent) can build with,
stored onchain with ABX FS. Every file gets a permanent URL. No server, no hosting.

## What's here

| Folder | What it is | Live on testnet |
|---|---|---|
| `pack/` | Asset pack for one token (#1061): character, tiles, objects, enemies, plus `manifest.json` and `llms.txt` | https://84532-2c3ae02f932a921820e209aaad2164225b023dc9-7.abxfs.app/ |
| `lookup/` | One HTML page. Type any token ID, it reads the contract live and splits it into layers you can download, plus the playable level | https://84532-2c3ae02f932a921820e209aaad2164225b023dc9-8.abxfs.app/#1061 |
| `site/` | An early platformer demo. Not needed, kept for reference | |
| `docs/manifest-draft.json` | Proposed index for the full 1,337 pack (filter by token, biome or trait) | |
| `docs/AGENT_PROMPT.md` | Paste this into your agent to build the full pack | |

## Where the art comes from

Everything comes from the contract. Call `tokenURI(id)` for id 1 to 1337:

- `attributes`: Type, Body, Eyes, Headwear, Biome, Level Length, Objective
- `image`: an SVG with 5 PNG layers (320x192 biome background, then Type, Body,
  Eyes and Headwear as idle strips of 32x32 frames)
- `animation_url`: a self-contained HTML playable level. The tiles, objects and
  enemies in `pack/` were cut from this. The levels stay in the contract; the pack
  points to them instead of copying them (they would add ~134 MB).

`lookup/index.html` shows how to read and decode it in the browser with no API key.

## Build the full pack

1. Open `docs/AGENT_PROMPT.md` and paste it into your agent (Claude Code, Codex, etc.).
2. It installs the ABX skill, pulls all 1,337 tokens, stores each trait layer and
   each biome's tiles once,
   writes the index and uploads to ABX FS on Base Sepolia (testnet) first.
   Expect about 2-4 MB: a few dollars on Base mainnet.
3. Check it, then upload to mainnet from your own wallet when you're happy.

## How ABX FS works, in one paragraph

You give it a folder of files (html, png, json). It writes them into contract
storage. Each file then has a permanent URL anyone can open. The folder you upload
is a project you own from your wallet. Docs: https://docs.abx.io

Art: CC0. Credit "The Manings by Maning" when you can.
