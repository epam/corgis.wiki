## Document goal
Provide overview of NEAR Protocol infrastructure for new joiners 

## Audience
Anyone who come from the enterprise environment and who do not have yet experience with distributed apps for blockchain. You can be front-end, back-end or full-stack developer, business analyst, QA engineer or manager. 

## Pre-requisits
* General understanding what blockchain is, what for it is used and what is its limitations
* General understanding how classical client-server apps, or web-apps work (tech-stack agnostic)

***

## Working environments
NEAR Protocol operates 3 blockchains (aka distributed databases):
1. Mainnet - real network, aka "Production"
1. Testnet - test network, aka "Staging"
1. Betanet - dev network, aka "Sandbox"

You can see their status here: https://status.nearprotocol.com/

## Accessing blockchain 
Each network has a facade (aka Backend) - as of now this is a single-entry point that Distributed Apps call when they want to interact with  blockchain accounts or smart contracts.