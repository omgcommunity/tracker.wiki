## OMG-JS 
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)

[![JavaScript Style Guide](https://cdn.rawgit.com/standard/standard/master/badge.svg)](https://github.com/standard/standard)

This is a Javascript library that allows you to interact with OmiseGo's MoreVP implementation of Plasma. It provides functions to:

1. Deposit (Eth/Token) from the Root chain into the Child chain.
2. Transact on the Child chain.
3. Exit from the Child chain back to the Root chain.
4. Challenge an invalid exit.

## Compatibility

This library is currently compatible with version 0.3 of the OMG Network.
Below you can find a compatibility table of `omg-js` with `elixir-omg` and `plasma-contracts` SHAs

| Version | elixir-omg | plasma-contracts |
| --- | --- | --- |
| 3.0.0-alpha.13 (current) | 40f899b | 835d10c |
| 3.0.0-alpha.12 | 02e67bf | a7e8503 |
| 3.0.0-alpha.6 | 70e9a68 | 1608296 |

## Getting Started

The project is organized into 3 submodules:

1. @omisego/omg-js-rootchain
2. @omisego/omg-js-childchain
3. @omisego/omg-js-util

You can use any of them separately, or all at once by importing the parent `@omisego/omg-js` package

#### Node
Requires Node >= 8.11.3 < 13.0.0
```
npm install @omisego/omg-js
```