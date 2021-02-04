Welcome to the corgis wiki!
Here we can find all the related documentation to developing smart contracts in NEAR.

https://docs.near.org/docs/roles/developer/quickstart

- Why better use the `testnet` when developing
- Definition of Smart Contracts (good comparison with serverless functions)
- Definition of Gas
- Description of NEAR networks
- How to develop smart contract in both Rust and AssemblyScript

## Networks
Here is a description of the networks available in NEAR with links to Network Explorers and Wallets:
https://docs.near.org/docs/roles/developer/networks

Status of all networks: https://status.nearprotocol.com/

If you want to run your own Betanet or Testnet: https://github.com/near/nearup

## Local network
In particular there is the `localnet`, for local development.
From the NEAR Quickstart:

> While it's possible to run a local version of a blockchain while developing, this may have drawbacks:
> 
> - It can consume a lot of memory and storage resources.
> - When it comes time for other accounts or smart contracts to interact with your smart contract, it's not publicly available.
> - Smart contract code may run nearly instantaneously, which is not how it will behave on the real blockchain.
> - Gas prices may fluctuate depending on the validators, and this will not be accounted for with a local blockchain.

Even if it not recommended, it might be well suitable for automated test.
That is why we might want to use `localnet` to test our CI/CD pipeline.

## Corgis in action
- original version (does not work): https://corgis.near.org/
- work-in-progress version: https://epam.github.io/corgis/
- local development version (cloned from this repo) seems to work

## Various resources
- NEAR Protocol on Coinmarketcap: https://coinmarketcap.com/currencies/near-protocol/
- NEAR Discord server: https://discord.gg/GaFPQaU4
- NEAR DEV Telegram chat: https://t.me/neardev