_Put here all your questions in random order_

* What are communication channels - Telegram, Discord, Slack, etc. to follow, especially on tech topics?
> Client prefers Discord, will create a private channel there for specific questions on Corgis/relationships/"Product Owner" questions. Matt is main partner; Invite link to our NEAR Discord: https://discord.gg/GaFPQaU4
> Periodic call sync, cadence tbd, e.g. 1x week - to be setup by Alexandra and Dani
> Urgent help on generic tech topics -> post to Dev channel in Discord, or post to StackOverflow

* Is our overall approach with forking the repo and working on it in EPAM github account is OK for you? We won't commit into your repo until very end.
> it is OK! 

* Do we have some kind of design layout or do we have creative freedom, starting from an already existing design? (https://corgis.near.org/)
> Design to follow: clean, minimal, modern looking please. 
> Design Code: not complicated to theme or update. No "divception", no awkward classes / overrides. Thanks!
> Design examples: https://opensea.io/collection/art, https://zora.co/

* What are the exact chances of corgis rarity generating?
> in Smartcontract
> name length to be limited (32b/c), but will be stored also in blockchain/smartcontract as well as everything else

* One Smartcontract or many>
> Ask Peter/Matt in Discord

* How Auction works?
> True auction preferred, think Ebay
> Buy-it-now price possible
> 
> 1) if minimum price (buy-instantly price) to be set by seller or it is 0 or it is any other value?
> 2) timespan how long auction lasts or no limit (until manual withdrawal)?
> 3) can user withdraw Corgie from auction, any limits (until no bids, or any time?) o
> 4) Escrow: does it mean that project should support full auction with bidding on corgis with different amounts, min. amount? or only fix-price selling (take it or leave it?)

* Commissions on transaction: who pays - seller or buyer (e.g. when selling back to Store, etc.)?
> In CryptoKitties: When you make an offer your ether is held in escrow by the offers smart contract. While in escrow it’s untouchable unless your offer is accepted by the owner or canceled by you. You can cancel your offer any time to retrieve your ether, but you will be charged the 3.75% fee. Alternatively, you can wait until your offer reaches its one-day expiry and pay only the 0.001 ETH flat rate. (https://www.cryptokitties.co/faq#help-my-problem-wasn't-addressed-here-how-do-i-contact-the-cryptokitties)
> In Corgies: grace period to return the Corgi back to Store (Corgie will be burned)
> User who initiates transaction always pays all associated transaction fees (gas fee). Users will always pay fees for interacting with smart contracts, there's no refund for "gas burnt".
> Note on storage: If a user returns a corgi, they get N back automatically if the storage used by the corgi is cleared (removed from contract storage data structures) this is done automatically. This is different from gas burnt for computation.

* What is rpc.testnet.near.org and where is it deployed, what is handing requests there, where is this documented?
> RPC runs in GCP, it is a facade/interface to blockchain.
> All apps talk to RPC that is a load-balancer layer between DApp end-users and validator
> Currently 3x networks, both static -> testnet and mainnet and 3rd one (tbd)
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
> Prefer Vanilla JS. No Typescript required.
> Smth that is used by lots of people, mainstream components -> 'more GH starts the better'

* Resources
> https://examples.near.org
> https://wallet.testnet.near.org
> https://explorer.near.org

* CI and testing - how to run CI in Github that tests Smartcontract in Rust against Testnet?
> https://github.com/near-apps/nearbp / yarn && yarn test:deploy -> runs /test/app.test.js
> Jest test wrapper
> Rust unit tests -> yarn test:unit -> runs rust unit tests
> Github Actions are yet to be explored
> Jenkins was used for CI in NEAR earlier

* 