To setup the repository and test out the scripts, you can either choose to test out the deployed contracts on Mumbai // Görli network or deploy your own set of contracts.

## Test deployed contracts

All addresses for the deployed contracts can be found in [mumbai.json](../blob/develop/scripts/helpers/mumbai.json) file. The ones we'll be interacting with on both networks are:

### Network: Mumbai 
|Contract|Address (Mumbai)|
|---|---|
|SubredditPoints|[`0xc4f93FeF8086c452134B0F15a5AE963ACe6A7748`](https://mumbai-explorer.matic.today/address/0xc4f93FeF8086c452134B0F15a5AE963ACe6A7748/transactions)|
|Distributions|[`0xd7ab2634121e7afCE48b2A8Ea5db908869158D3E`](https://mumbai-explorer.matic.today/address/0xd7ab2634121e7afCE48b2A8Ea5db908869158D3E/transactions)|
|Subscriptions|[`0x94B8f2A9a36Be215F2D4211DFee523f204f0a897`](https://mumbai-explorer.matic.today/address/0x94B8f2A9a36Be215F2D4211DFee523f204f0a897/transactions)|
### Network: Görli
|Contract|Address (Görli)|
|---|---|
|SubredditPoints|[`0x0e7e9e6Cc56F356e412F6b7CA63Da0a883243fC0`](https://goerli.etherscan.io/address/0x0e7e9e6Cc56F356e412F6b7CA63Da0a883243fC0)|
|MintableERC20Predicate|[`0x54C39834035d32Fe785557E2c26016F1fFb4C3d4`](https://goerli.etherscan.io/address/0x54C39834035d32Fe785557E2c26016F1fFb4C3d4)|
|WithdrawManager (Proxy)|[`0x2923C8dD6Cdf6b2507ef91de74F1d5E0F11Eac53`](https://goerli.etherscan.io/address/0x2923C8dD6Cdf6b2507ef91de74F1d5E0F11Eac53)|
|FastExit|[`0x8a7490Fc46885e0795051Af9a28A3852A988E34f`](https://goerli.etherscan.io/address/0x8a7490Fc46885e0795051Af9a28A3852A988E34f)|
|ExitNFT|[`0xE2Ab047326B38e4DDb6791551e8d593D30E02724`](https://goerli.etherscan.io/address/0xE2Ab047326B38e4DDb6791551e8d593D30E02724)|

## Setup

Clone the repository

```bash
$ git clone https://github.com/maticnetwork/reddit-bakeoff-poc.git
$ cd reddit-bakeoff-poc
```

### Install Dependencies

```bash
$ npm install
```

### Add configurations

The scripts will look for owner account's private key inside `/secrets.json`. This owner account is the owner of Reddit's contracts for [generating claim](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/child/Distributions_v0.sol#L67) and [funding randomly generated users for Gas](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L38).

The secrets.json should look something like this:

```bash
{
  "privateKeys": {
    "owner":""
  }
}
```

Inside `/config/default.json` add Goerli network's RPC.

```bash
{
  "dev": {
    ...
  },
  "mumbai": {
    ...
    ...
    "parent": {
      "rpc": "https://goerli.infura.io/v3/<GOERLI-API-KEY>"
    },
    ...
  }
}

```

### Export environment variable 

```bash
export NETWORK=mumbai
```

### Run Tests (scripts)

#### 1. `test1.js` Test minting, transferring and subscription (burning) of SubredditPoints Token Contract on Matic.

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test1.js
```

**What the script does**: It generates 2 random user accounts: user1 and user2. The owner account signs a claim for user1 which is then submitted to mint some amount of tokens (the number of tokens is configurable [here](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L15)). User1 does a simple transfer of tokens to user2, and then performs a `subscribe` (burning tokens).

**Network:** These operations happen on Matic Network.

**Function Calls**: 
- [`claim`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L93) on [Distributions.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/child/Distributions_v0.sol)
- [`operatorSend`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L134) on [SubredditPoints.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/child/SubredditPoints_v0.sol)
- [`subscribe`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L152) on [Subscriptions.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/child/Subscriptions_v0.sol#L62)


#### 2. `test2.js` Test initiation of withdraw from Matic (Matic -> Ethereum)

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test2.js
```

**What the script does**: It generates 1 random user account: user1. The owner account signs a claim for user1 which is then submitted to mint some amount of tokens (the number of tokens is configurable [here](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test2.js#L71)). User1 initiates a withdraw transaction on [SubredditPoints.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/child/SubredditPoints_v0.sol#L179). The transaction hash is included in a block which needs to be checkpointed before user1 can claim their asset on Ethereum. (read: [What are checkpoints?](Withdraw:-How-to-exit-from-Matic-chain))

The script locally stores user's and transaction's information in a file `/info.json` to query for checkpoint inclusion and confirmation of withdraw later.

> Matic's [Javascript SDK](https://github.com/maticnetwork/matic.js/) is used in the scripts for withdraw operations.

**Network:** These operations happen on Matic Network.

**Function Calls**: 
- [`burn`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test2.js#L98) on [SubredditPoints.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/child/SubredditPoints_v0.sol)

#### Helpers: To check for checkpoint inclusion

You can run 
```bash
$ node scripts/helpers/checkpoint-inclusion
```
to query for the status of inclusion of your burnt transaction in a checkpoint.

You can also query for any specific block, like:
```bash
$ node scripts/helpers/checkpoint-inclusion <block-number>
```

#### 3. `test2-exit.js` Confirmation of withdraw from Matic (Matic -> Ethereum)

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test2-exit.js
```

**What the script does**: Once the checkpoint has went through (running `node scripts/helpers/checkpoint-inclusion` returns `success`), the user can confirm their exit from Matic. The script [submits](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test2-exit.js#L74) the burn transaction hash and to the [predicate](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/root/predicate/MintableERC20Predicate.sol) on Ethereum. (read: [What are predicates?](./Predicates))

The confirmation of the transaction mints a new ExitNFT and transfer to the user. This ExitNFT can be used to claim the assets later. (read: [What is ExitNFT?](./Withdraw:-How-to-exit-from-Matic-chain))

The script is dependent on `test2.js` and queries from the locally stored `/info.json`

> Matic's [Javascript SDK](https://github.com/maticnetwork/matic.js/) is used in the scripts for withdraw operations.

**Network:** These operations happen on Matic Network.

**Function Calls**: 
- [`startExitWithBurntTokens`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/root/predicate/ERC20Predicate.sol#L2259) on [MintableERC20Predicate.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/root/predicate/ERC20Predicate.sol): This function internally calls [WithdrawManager](https://github.com/maticnetwork/contracts/blob/develop/contracts/root/withdrawManager/WithdrawManager.sol)'s [addExitToQueue](https://github.com/maticnetwork/contracts/blob/743bd12c04d01cfc4b562e508ef9862d0ee560cf/contracts/root/withdrawManager/WithdrawManager.sol#L178).  


#### 4. `test3-plasma-exit.js` Processing Exits after the Challenge Period ends

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test3-plasma-exit.js
```

**What the script does**: A user with a valid ExitNFT in their account can claim their tokens after the Challenge Period ends (read: [What is Challenge Period?](Withdraw:-How-to-exit-from-Matic-chain)). The script calls `processExits` on `WithdrawManager.sol`, effectively burning the ExitNFT and minting the tokens into owner's account.

The script is dependent on `test2.js` and queries from the locally stored `/info.json`

Note: processExits can be called by anyone with enough funds.

> Matic's [Javascript SDK](https://github.com/maticnetwork/matic.js/) is used in the scripts for withdraw operations.

**Network:** These operations happen on Gorli Test Network (Ethereum).

**Function Calls**: 
- [`processExits`](https://github.com/maticnetwork/contracts/blob/743bd12c04d01cfc4b562e508ef9862d0ee560cf/contracts/root/withdrawManager/WithdrawManager.sol#L219) on [WithdrawManager.sol](https://github.com/maticnetwork/contracts/blob/743bd12c04d01cfc4b562e508ef9862d0ee560cf/contracts/root/withdrawManager/WithdrawManager.sol): This function internally calls [MintableERC20Predicate](https://github.com/maticnetwork/contracts/blob/743bd12c04d01cfc4b562e508ef9862d0ee560cf/contracts/root/withdrawManager/WithdrawManager.sol#L247)'s [onFinalizeExit](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/root/predicate/MintableERC20Predicate.sol#L14).  


#### 5. `test4-fast-exit.js` Processing Exits bypassing the Challenge Period

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test4-fast-exit.js
```

**What the script does**: A user with a valid ExitNFT in their account can swap their tokens (with a valid signature) from the FastExit contract to instantly receive their assets on Main network.

The script is dependent on `test2.js` and queries from the locally stored `/info.json`

> Matic's [Javascript SDK](https://github.com/maticnetwork/matic.js/) is used in the scripts for withdraw operations.

**Network:** These operations happen on Gorli Test Network (Ethereum).

**Function Calls**: 
- [`swap`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test3-fast-exit.js#L80) on FastExit.sol
- 