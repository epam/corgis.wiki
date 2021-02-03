* What are communication channels?
> Discord preferred, Dani and Alexandra will create a private channel there for specific questions on Corgis/relationships/"Product Owner" questions. Matt is main partner. Invite link to our NEAR Discord: https://discord.gg/GaFPQaU4
> Periodic call sync, cadence tbd, e.g. 1x week - to be setup by Alexandra and Dani
> Urgent help on generic tech topics -> post to Dev channel in Discord, or post to StackOverflow

* Is our overall approach with forking the repo and working on it in EPAM github account is OK for you? We won't commit into your repo until very end.
> it is OK - confirmed by both Matt and Dani!

* Do we have some kind of design layout or do we have creative freedom, starting from an already existing design? (https://corgis.near.org/)
> Design to follow: clean, minimal, modern looking please. 
> Design Code: not complicated to theme or update. No "divception", no awkward classes / overrides. Thanks!
> Design examples: https://opensea.io/collection/art, https://zora.co/

* Minting Corgies
> Rarity and all other attributes are stored in Smartcontract
> Name length to be limited (32bytes or characters), but will be stored also in blockchain/smartcontract as well as everything else
> Idea: every user gets first Corgie for free
> Idea: user can return Corgie to the shop within some grace period (e.g. 1h or 24h after Corgie is minted). Corgie will be burned. 
> Note on storage: If a user returns a Corgi, they get N back automatically when the storage used by the Corgi is cleared (removed from contract storage data structures) this is done automatically. This is different from gas burnt for computation.

* One Smartcontract for everything or separate contracts for minting and for marketplace?
> Ask Peter/Matt in Discord

* How Auction works?
> True auction preferred, think of Ebay. 
> Idea: Buy-it-now price (minimum price) possible
> Idea: Auction expiration time possible (in CryptoKitties this is 24h, here might be different - tbd)
> User can withdraw Corgie from auction. 
> Idea: user can withdraw Corgin only until no one bids
> Escrow: required to ensure bidder has money to pay if s_he wins. 

* Commissions on transaction: who pays - seller or buyer (e.g. when selling back to Store, etc.)?
> In CryptoKitties: When you make an offer your ether is held in escrow by the offers smart contract. While in escrow it’s untouchable unless your offer is accepted by the owner or canceled by you. You can cancel your offer any time to retrieve your ether, but you will be charged the 3.75% fee. Alternatively, you can wait until your offer reaches its one-day expiry and pay only the 0.001 ETH flat rate. (https://www.cryptokitties.co/faq#help-my-problem-wasn't-addressed-here-how-do-i-contact-the-cryptokitties)
> User who initiates transaction always pays all associated transaction fees (gas fee). Users will always pay fees for interacting with smart contracts, there's no refund for "gas burnt".

* What is rpc.testnet.near.org and where is it deployed, what is handing requests there, where is this documented?
> RPC runs in GCP, it is a facade/interface to blockchain. Not our job to hack on it now
> All apps talk to RPC that is a load-balancer layer between DApp end-users and validator
> Currently 3x networks -> mainnet, testnet and betanet
> Docs on RPC to be provided by Matt, but we can ask on Discord
> 200OK are OK for error responses, nothing to fix 
> should be opened globally, not rate limiting or any weird limits. 
> pending requests might be an issue -> wait a minute
> configurable, see /src/config.js

* Tooling
> Near API JS allows smooth connection to RPC - https://github.com/near/near-api-js / npm near-api-js
> There is a CLI if needed to troubleshoot on lower levels (https://github.com/near/near-cli / npm i -g near-cli
/ 'near contractName call', 'near contractName view' / 'near contractName view {"corgiId": 1}')
> Rust smartcontracts, check https://github.com/near/near-sdk-rs, ref 100% up to date - https://docs.rs/near-sdk/2.0.1/near_sdk/
> Aim at average web developer and choose appropriate tooling. Do not make it overcomplicted. Refrain from using too many packages. 
> SASS is OK for CSS. 
> Prefer Vanilla JS. No Typescript.
> Smth that is used by lots of people, mainstream components -> 'more GH starts the better'

* CI and testing - how to run CI in Github that tests Smartcontract in Rust against Testnet?
> https://github.com/near-apps/nearbp / yarn && yarn test:deploy -> runs /test/app.test.js
> Jest test wrapper
> Rust unit tests -> yarn test:unit -> runs rust unit tests
> Github Actions are yet to be explored
> Jenkins was used for CI in NEAR earlier