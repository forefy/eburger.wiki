# Advanced compilation
Eburger will try to install the correct solidity version and compile the code for you, so read this only if you are having troubles with compiling automatically.

- First, locate the folder at the root of all the packages, for example in hardhat `node_modules`.
- From that directory, run `solc` to compile the contract to a JSON formatted AST (Abstract Syntax Tree)
    ```
    solc --combined-json abi,ast,bin,bin-runtime,srcmap,srcmap-runtime,userdoc,devdoc,hashes ../contracts/SomeContract.sol --allow-paths . > ../eburger/contract_outputs/SomeContract.json
    ```
- Compile time errors can be usually solved by following error messages, fixing the code, or changing the `solc` version with `solc-select install x.x.x && solc-select use x.x.x` where x.x.x. is the required solidity version (e.g. `0.8.0`)
- Double check that you can now see the contract JSON AST under `eburger/contract_asts`
- Run `python main.py -ast contract_outputs/SomeContract.json`

If you found a contract you couldn't run eBurger on, open an issue ‼️  we'll happily try it for you!