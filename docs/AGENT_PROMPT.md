# Paste this into your agent

```
I want to turn my NFT collection, The Manings, into an asset pack that people and
AI agents can build with, stored onchain with ABX FS.

Collection: The Manings, 1,337 CC0 pixel characters, Ethereum mainnet.
Contract: 0xb57f168a86bf9e32dcb273b5dd1319674219e018
tokenURI(id) for id 1 to 1337 returns URL-encoded JSON with attributes, an SVG
image holding 5 PNG layers, and animation_url (a base64 HTML playable level).

This repo has a working example for one token: pack/ (the output shape) and
lookup/index.html (how to read and decode the contract). Read both first.

Steps:
1. Set up ABX (needs Node 22.13+):
     npm install -g @artblocks/abx-cli@latest
     abx skill install
     abx doctor
   The skill loads on your next session. To use it now, run `abx skill path`
   and read the SKILL.md it prints. Then run `abx utils` and read how ABX FS uploads work.
2. Write a script that reads all 1,337 tokens from a public Ethereum RPC
   (cache results locally so it can resume).
3. Save each trait layer (Type, Body, Eyes, Headwear) ONCE per trait value,
   not once per token. Tokens share traits, so this is a few hundred files,
   not thousands. Per token, save only a static + idle character image.
4. Pull tiles, objects and enemies out of the playable levels. They repeat
   per biome, so store each biome's set once, not per token.
   Do NOT copy the playable levels themselves (~100 KB each, ~134 MB total).
   They're already onchain: the manifest points to tokenURI(id).animation_url.
5. Write manifest.json using docs/manifest-draft.json as the shape, and an
   llms.txt that tells an agent how to use the pack.
6. Before uploading, print the total size. It should be roughly 2-4 MB.
   If it's much bigger, something is being duplicated: fix that first.
7. Upload to ABX FS on Base Sepolia (testnet). Show me the URL and the cost.
   Don't upload to mainnet until I say so.

Keep files small: native-size PNGs, and note in the manifest how to scale them.
```
