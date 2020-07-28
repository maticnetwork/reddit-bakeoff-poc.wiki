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

```json
{
  "privateKeys": {
    "owner":""
  }
}
```

Inside `/config/default.json` add Goerli network's RPC.

```json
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


#### 1. `test2.js` Test initiation of withdraw from Matic (Matic -> Ethereum)

(Note: run the following command from the root of the directory)
```bash
$ node scripts/test2.js
```

**What the script does**: It generates 2 random user accounts: user1 and user2. The owner account signs a claim for user1 which is then submitted to mint some amount of tokens (the number of tokens is configurable [here](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L15)). User1 does a simple transfer of tokens to user2, and then performs a `subscribe` (burning tokens).

**Network:** These operations happen on Matic Network.

**Function Calls**: 
- [`claim`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L93) on [Distributions.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/child/Distributions_v0.sol)
- [`operatorSend`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L134) on [SubredditPoints.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/develop/contracts/child/SubredditPoints_v0.sol)
- [`subscribe`](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/scripts/test1.js#L152) on [Subscriptions.sol](https://github.com/maticnetwork/reddit-bakeoff-poc/blob/8a6dd8153f6dcf2d449cbfacb108a8c9993f7775/contracts/child/Subscriptions_v0.sol#L62)

