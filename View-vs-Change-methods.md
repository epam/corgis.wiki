To invoke a method on a smart contract you must choose either a **View call** or a **Change call**.  In this context we might say "View call" or "View method" interchangeably.

**View Calls**
View calls (ie. view methods) are made via the RPC interface `query(call function)`  which executes the specified methods in a read-only environment.  The call is not recorded on chain and so can not be proven to have happened.  `near-api-js` refers to these calls as "view methods" and NEAR CLI supports this feature through the `near view` command

**Change Calls**
Change calls (ie. change methods) are made via the RPC interface `broadcast_tx` with the function call being represented by a `FunctionCall` action in the signed transaction sent to the network.  The function call is executed on the chunk-producing nodes and the result is recorded on, and therefore provable using, the blockchain.  `near-api-js` refers to these calls as "change methods" and NEAR CLI supports this feature through the `near call` command

**View Call may NOT be allowed**
Any functions which access the environment or induce cross-contract calls of any kind (eg. transfer, deploy, add / remove keys, etc) require the use of a a change method (ie. a signed transaction). See the restrictions documented here (https://docs.near.org/docs/develop/contracts/as/intro#potential-gotchas),

**Choosing Change Call when View Call is OK**
Developers may choose whether to use view or change calls depending on their needs.  

If only a view call is required, it is certainly more cost effective to make a view call when trying to read information from the blockchain without changing state. View calls are actually charged to the RPC node providers who pay for the gas in this case, see below *"who pays for view calls"*

On the other hand, if a developer wants to make changes to the blockchain, or in some cases  just wants to _record the fact that a view call was made_, they would choose to sign and send the function call as a change call.  Although this would cost more than is necessary for a view call, the benefit is in having a verifiable record of the call being made in the first place.  

**Paying for View Calls**
Because view calls don't change anything, they don't need consensus. This means anyone can run it on their node, on their computer, or whatever.

In reality, developers are paying to RPC data providers (like Infura on Etheruem) in the bulk of requests (like $5/mo per 100k requests).

On NEAR you either using free RPC nodes that are run by Near Inc or Figment provides paid service with API keys / dashboarding and other features.

`nearcore` has two separate gas limiting config values for `max_gas_burnt` and `max_gas_burnt_view`  that are set at genesis and these are the same value on TestNet ... `200 Tgas`.  Apparently the `max_gas_burnt_view` is either not used or can be overridden by any RPC server to extend allowed queries over 200 Tgas (~ 200 ms on the wall clock)

- https://github.com/near/nearcore/blob/1e88c6c699e3a2c49c6cbd09d284f69885982e80/runtime/near-vm-logic/src/logic.rs#L117-L121
- https://github.com/near/nearcore/blob/2d674fa7a9f09382ea3be4b372a764d2e9f55d69/runtime/runtime/src/state_viewer.rs#L161
