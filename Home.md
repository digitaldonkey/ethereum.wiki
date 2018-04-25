<small>Linking Documentation Pages. Some might be in feature branches. </small>

[Ethereum module readme](https://github.com/digitaldonkey/ethereum#drupal-ethereum)

[Smart Contract Calling (ethereum_smartcontract submodule)](https://github.com/digitaldonkey/ethereum/blob/8.x-1.x/ethereum_smartcontract/Readme.md#ethereum-smart-contract-entity)

[Challenge Response Authentication](https://github.com/digitaldonkey/ethereum/tree/feature-ethereum_signup/ethereum_signup#ethereum-signup) (ethereum_signup submodule)

[Pluggable Transaction signers](https://github.com/digitaldonkey/ethereum/blob/feature-ethereum_signup/ethereum_txsigner/Readme.md#ethereum-transaction-signer) (ethereum_txsigner submodule)

* [Metamask Mascara TX signer](https://github.com/digitaldonkey/ethereum/blob/feature-ethereum_signup/ethereum_txsigner/js/mascara/Readme.md#metamask-mascara-wrapper)
* [Alternative Approach from 	amateescu](https://github.com/digitaldonkey/ethereum/pull/20)

[Ethereum registry submission](https://github.com/digitaldonkey/ethereum/blob/feature-ethereum_signup/ethereum_user_connector/Readme.md#ethereum-user-connector) (ethereum_user_connector)<br />
is the first *smart contract* based Drupal module. It is a very simple Registry based on the [register_drupal_ethereum](https://github.com/digitaldonkey/register_drupal_ethereum/blob/master/contracts/RegisterDrupal.sol) contract written in [Solidity](http://solidity.readthedocs.io/en/latest/). The contract is just an example and not tested. But it is a basic example of a Paywall system. It basically allows a registered user to submit to a registry (which might require some payment in a slightly modified contract). The signup by the user calls a check in Drupal backend, which will add/remove a role based on the data in the contract registry.