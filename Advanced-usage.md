# Advanced compilation targets
eBurger will try to install the correct solidity version and compile the code for you. If certain framework files are present in the path (like `foundry.toml`), eBurger will try to install and use the native CLI tooling for the project.

If the framework is not yet supported, or the project is written in an exotic way, eBurger can still analyze the codebase as long as you can find a way to generate the Solidity AST in a JSON format.

Once you have a JSON AST, run `eburger -ast contract_ast.json` to continue.


If you found a contract you couldn't run eBurger on, open an issue ‼️  we'll happily try it for you!


# eBurger outputs
```bash

```
```bash
.
├── .eburger #
│   └── solidity-files-cache.json
├── eburger-output.json
```
