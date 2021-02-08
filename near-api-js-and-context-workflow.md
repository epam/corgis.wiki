## Initialize Contract

First we need to know what the [Contract](https://near.github.io/near-api-js/classes/_contract_.contract.html) interface is:

```javascript
class Contract {
  readonly account: Account;
  readonly contractId: string;
  constructor(
    account: Account,
    contractId: string,
    options: {
      viewMethods: string[];
      changeMethods: string[];
    }
  );
}
```

In viewMethods and changeMethods we define methodNames which are then set in contract properties and we will use them to interact with blockchain throw the RPC. The RPC is the proxy to access the blockchain, the choice of which depends on the environment:

Examples:

```sh
NODE_ENV=mainnet: https://rpc.mainnet.near.org
NODE_ENV=testnet: https://rpc.testnet.near.org
NODE_ENV=development: https://rpc.testnet.near.org
```

`NODE_ENV=development` is set by default.

Before FrontEnd app start we must initialize Contract to use it in future. First of all to initialize Contract we should create the [NearConfig](https://near.github.io/near-api-js/modules/_near_.html#nearconfig).

Take a look on it's interface:

```javascript
type NearConfig = {
  keyStore?: KeyStore;
  signer?: Signer;
  deps?: {
    keyStore: KeyStore;
  };
  helperUrl?: string;
  initialBalance?: string;
  masterAccount?: string;
  networkId: string;
  nodeUrl: string;
};
```

[KeyStore](https://near.github.io/near-api-js/classes/_key_stores_keystore_.keystore.html) is used to verify that only you can use your account data. KeyStore is stored locally and can be fetched using:

```javascript
nearlib.keyStores.BrowserLocalStorageKeyStore();
```

[Signer](https://near.github.io/near-api-js/classes/_signer_.signer.html) - it is a class which consists of methods that use your accountId and networkId (one of the targeted networks described above).

Well, we should create `async function InitContract()` and `nearConfig`. The next step is to establish the connection with RPC. We can do it like this:

```javascript
const near = await nearlib.connect(nearConfig);
```

Then we need to access wallet and load account data:

```javascript
const walletConnection = new nearlib.WalletConnection(near);

let currentUser;
if (walletConnection.getAccountId()) {
  currentUser = {
    accountId: walletConnection.getAccountId(),
    balance: (await walletConnection.account().state()).amount,
  };
}
```

And finally we can create new Contract:

```javascript
const contract = await new nearlib.Contract(walletConnection.account(), nearConfig.contractName, {
  // View methods are read only. They don't modify the state, but usually return some value.
  viewMethods: ['getCorgi', 'getCorgisList', 'displayGlobalCorgis'],
  // Change methods can modify the state. But you don't receive the returned value when called.
  changeMethods: ['transferCorgi', 'createCorgi', 'deleteCorgi'],
  // Sender is the account ID to initialize transactions.
  sender: walletConnection.getAccountId(),
});
```

Let's talk about these view and change methods.

## viewMethods/changeMethods

So, they are stored in the near blockchain itself, near-api-js is a tool to call them, but provided that we deploy contracts beforehand.

For each of viewMethods applied the next function:

```javascript
(methodName) => {
  Object.defineProperty(this, methodName, {
    writable: false,
    enumerable: true,
    value: nameFunction(methodName, async (args = {}, ...ignored) => {
      if (ignored.length || Object.prototype.toString.call(args) !== '[object Object]') {
        throw new errors_1.PositionalArgsError();
      }
      return this.account.viewFunction(this.contractId, methodName, args);
    }),
  });
};
```

[account.viewFunction](https://near.github.io/near-api-js/classes/_account_.account.html#viewfunction) example:

```javascript
async viewFunction(contractId, methodName, args) {
  args = args || {};
  this.validateArgs(args);
  const result = await this.connection.provider.query(`call/${contractId}/${methodName}`, serialize_1.base_encode(JSON.stringify(args)));
  if (result.logs) {
    this.printLogs(contractId, result.logs);
  }
  return result.result && result.result.length > 0 && JSON.parse(Buffer.from(result.result).toString());
}
```

for changeMethods:

```javascript
(methodName) => {
  Object.defineProperty(this, methodName, {
    writable: false,
    enumerable: true,
    value: nameFunction(methodName, async (args = {}, gas, amount, ...ignored) => {
      if (ignored.length || Object.prototype.toString.call(args) !== '[object Object]') {
        throw new errors_1.PositionalArgsError();
      }
      validateBNLike({ gas, amount });
      const rawResult = await this.account.functionCall(this.contractId, methodName, args, gas, amount);
      return providers_1.getTransactionLastResult(rawResult);
    }),
  });
};
```

[account.functionCall](https://near.github.io/near-api-js/classes/_account_.account.html#functioncall) example:

```javascript
async functionCall(contractId, methodName, args, gas, amount) {
  args = args || {};
  this.validateArgs(args);
  return this.signAndSendTransaction(contractId, [transaction_1.functionCall(methodName, Buffer.from(JSON.stringify(args)), gas || DEFAULT_FUNC_CALL_GAS, amount)]);
}
```

[signAndSendTransaction](https://near.github.io/near-api-js/classes/_account_.account.html#signandsendtransaction) returns Promise<[FinalExecutionOutcome](https://near.github.io/near-api-js/interfaces/_providers_provider_.finalexecutionoutcome.html)>

## React Context

Well, after all we need to be able to interact with API using UI. We will use React Context to do this, so our `InitContract` should return `contract`, `currentUser`, `nearConfig`, `walletConnection` and `near`. We already created all the variables and established the connection in the body of function so now we can just return them.

```javascript
return {
  contract,
  currentUser,
  nearConfig,
  walletConnection,
  near,
};
```

After that we use `InitContract`, wait for all the connections and then we can start our app:

```javascript
window.nearInitPromise = InitContract()
  .then(({ contract, currentUser, nearConfig, walletConnection, near }) => {
    const app = (
      <NearContextProvider currentUser={currentUser} nearConfig={nearConfig} wallet={walletConnection} near={near}>
        <ContractContextProvider Contract={contract}>
          <App />
        </ContractContextProvider>
      </NearContextProvider>
    );

    ReactDOM.render(app, document.getElementById('root'));
  })
  .catch(console.error);
```

So, we need to create `NearContext` and `ContractContext` like so:

```javascript
export const ContractContext = React.createContext();

export const ContractContextProvider = ({ Contract, children }) => {
  const [contractState, dispatchContract] = useReducer(contractReducer, initialState);

  return <ContractContext.Provider value={value}>{children}</ContractContext.Provider>;
};
```

We use reducer to interact with the state. So, in the `ContractContextProvider` we need to define methods: `clear`, `getCorgi`, `getCorgisList`, `displayGlobalCorgis`, `transferCorgi`, `createCorgi`, `deleteCorgi` and then bind them with the Contract methods and reducer.

Example:

```javascript
const createCorgi = useCallback(
  (name, color, backgroundColor, quote) => {
    dispatchContract({ type: CREATE_START });
    Contract.createCorgi({ name, color, backgroundColor, quote }, BOATLOAD_OF_GAS)
      .then(() => {
        dispatchContract({ type: CREATE_CORGI_SUCCESS });
      })
      .catch((error) => dispatchContract({ type: FAIL, error }));
  },
  [Contract]
);
```

In the `NearContextProvider` we also define `signIn` and `signOut` methods:

```javascript
const signIn = useCallback(() => {
  wallet.requestSignIn(nearConfig.contractName, 'NEAR Corgi');
}, [wallet, nearConfig]);

const signOut = useCallback(() => {
  wallet.signOut();
  setTimeout(setLoading(true), 2000);
  window.location = '/';
  setLoading(false);
}, [wallet]);
```

And finally we can access them in every component:

```javascript
const nearContext = useContext(NearContext);
const contractContext = useContext(ContractContext);
```

To be continued...
