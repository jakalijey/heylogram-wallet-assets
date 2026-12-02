# Adding a token

One pull request per token.

## Files

```
blockchains/<network>/assets/<contract address>/info.json
blockchains/<network>/assets/<contract address>/logo.png
```

- **Folder name:** the contract address. On EVM networks use the checksummed form (mixed case, as block explorers show it). On NEAR use the token's account id, for example `token.example.near`.
- **logo.png:** PNG, exactly 256x256 pixels, under 100 KB, transparent or solid background.
- **info.json:**

```json
{
  "name": "Example Token",
  "symbol": "EXT",
  "type": "ERC20",
  "decimals": 18,
  "description": "One or two sentences on what the token is for.",
  "website": "https://example.com",
  "explorer": "https://polygonscan.com/token/0x...",
  "status": "active",
  "id": "0x...",
  "links": [
    { "name": "github", "url": "https://github.com/example" },
    { "name": "x", "url": "https://x.com/example" }
  ]
}
```

`type` is `ERC20` on Ethereum and its layer twos, `BEP20` on BNB Smart Chain and `NEP141` on NEAR. `id` repeats the folder name. `decimals` must match the contract.

## What gets merged

- The contract is deployed and verified on the network's main block explorer.
- The token has a working website that names this contract address.
- Name, symbol and decimals match the contract.

What does not: copies of other tokens' names or logos, and tokens whose only purpose is to be listed.

If your token is listed and something has changed, such as a new logo or website, a pull request that updates it is welcome too.
