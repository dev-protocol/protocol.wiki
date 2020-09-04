## ツール

結合ファイルは[truffle-flattener](https://www.npmjs.com/package/truffle-flattener)を使って作成する。

## 準備

```
npm install truffle-flattener -g
```

## 実行手順

必要に応じて下記コマンドを実行してください。

```
cd protocol
truffle-flattener contracts/src/allocator/Allocator.sol > flattened/allocator/Allocator.flattened.sol
truffle-flattener contracts/src/common/config/AddressConfig.sol > flattened/common/config/AddressConfig.flattened.sol
truffle-flattener contracts/src/dev/Dev.sol > flattened/dev/Dev.flattened.sol
truffle-flattener contracts/src/dev/DevMigration.sol > flattened/dev/DevMigration.flattened.sol
truffle-flattener contracts/src/lockup/Lockup.sol > flattened/lockup/Lockup.flattened.sol
truffle-flattener contracts/src/market/Market.sol > flattened/market/Market.flattened.sol
truffle-flattener contracts/src/market/MarketFactory.sol > flattened/market/MarketFactory.flattened.sol
truffle-flattener contracts/src/market/MarketGroup.sol > flattened/market/MarketGroup.flattened.sol
truffle-flattener contracts/src/metrics/MetricsFactory.sol > flattened/metrics/MetricsFactory.flattened.sol
truffle-flattener contracts/src/metrics/MetricsGroup.sol > flattened/metrics/MetricsGroup.flattened.sol
truffle-flattener contracts/src/policy/PolicyFactory.sol > flattened/policy/PolicyFactory.flattened.sol
truffle-flattener contracts/src/policy/PolicyGroup.sol > flattened/policy/PolicyGroup.flattened.sol
truffle-flattener contracts/src/policy/PolicySet.sol > flattened/policy/PolicySet.flattened.sol
truffle-flattener contracts/src/property/PropertyFactory.sol > flattened/property/PropertyFactory.flattened.sol
truffle-flattener contracts/src/property/PropertyGroup.sol > flattened/property/PropertyGroup.flattened.sol
truffle-flattener contracts/src/vote/VoteCounter.sol > flattened/vote/VoteCounter.flattened.sol
truffle-flattener contracts/src/withdraw/Withdraw.sol > flattened/withdraw/Withdraw.flattened.sol
truffle-flattener contracts/src/withdraw/WithdrawStorage.sol > flattened/withdraw/WithdrawStorage.flattened.sol
```