First you need to know what the Contract and Corgi interfaces are:

```
Contract {
  readonly account: [Account](https://near.github.io/near-api-js/classes/_account_.account.html);
  readonly contractId: string;

  constructor(account: [Account](https://near.github.io/near-api-js/classes/_account_.account.html), contractId: string, options: {
    viewMethods: string[];
    changeMethods: string[];
  }
}
```

```
Corgi {
  backgroundColor: HEX string
  color: HEX string
  id: string
  message: string
  name: string
  owner: string e.g. "owner.testnet"
  quote: string
  rate: "COMMON" | "UNCOMMON" | "RARE" | "VERY RARE" | "ULTRA RARE"
  sausage: number as string
  sender: string
}
```

In viewMethods and changeMethods we define methodNames which are then set in contract properties and fetched from connection.provider.query

for each of viewMethods applied the next function:

```
  (methodName) => {
    Object.defineProperty(this, methodName, {
      writable: false,
      enumerable: true,
      value: nameFunction(methodName, async (args = {}, ...ignored) => {
        if (ignored.length || Object.prototype.toString.call(args) !== '[object Object]') {
          throw new errors_1.PositionalArgsError();
        }
        return this.account.viewFunction(this.contractId, methodName, args);
      })
    });
  }
```

[account.viewFunction](https://near.github.io/near-api-js/classes/_account_.account.html#viewfunction) example:

```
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

```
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
      })
    });
  }
```

[account.functionCall](https://near.github.io/near-api-js/classes/_account_.account.html#functioncall) example:

```
  async functionCall(contractId, methodName, args, gas, amount) {
    args = args || {};
    this.validateArgs(args);
    return this.signAndSendTransaction(contractId, [transaction_1.functionCall(methodName, Buffer.from(JSON.stringify(args)), gas || DEFAULT_FUNC_CALL_GAS, amount)]);
  }
```

[signAndSendTransaction](https://near.github.io/near-api-js/classes/_account_.account.html#signandsendtransaction) returns Promise<[FinalExecutionOutcome](https://near.github.io/near-api-js/interfaces/_providers_provider_.finalexecutionoutcome.html)>

Contract example used in project:

```
const contract = await new nearlib.Contract(
  walletConnection.account(),
  nearConfig.contractName,
  {
    // View methods are read only. They don't modify the state, but usually return some value.
    viewMethods: ["getCorgi", "getCorgisList", "displayGolbalCorgis"],
    // Change methods can modify the state. But you don't receive the returned value when called.
    changeMethods: ["transferCorgi", "createCorgi", "deleteCorgi"],
    // Sender is the account ID to initialize transactions.
    sender: walletConnection.getAccountId(),
  }
);
```

After contract initializing we should initialize context like so:

```
export const ContractContext = React.createContext();

export const ContractContextProvider = ({ Contract, children }) => {
  const [contractState, dispatchContract] = useReducer(
    contractReducer,
    initialState
  );

  return (
    <ContractContext.Provider value={value}>
      {children}
    </ContractContext.Provider>
  );
```

In the ContractContextProvider we should also define methods: clear, getCorgi, getCorgisList, displayGolbalCorgis, transferCorgi, createCorgi, deleteCorgi and then bind them with Contract methods and reducer.

After that we should add ContractContextProvider the App.js

```
<ContractContextProvider Contract={contract}>
  {children}
</ContractContextProvider>
```

And finally we can have an access to them in every component:

```
const useContract = useContext(ContractContext)
```
