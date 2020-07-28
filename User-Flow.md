Initially the contracts has to be deployed on mumbai testnet. The web3 interaction methods have to be created and then the complete flow explained above in the overview section is simulated by writing a script that calls these web3 methods.

The subreddit token contract deployed on matic will be mapped to the corresponding contract on ethereum. 

When the users need to exit their community points token from matic, they need to burn their tokens on Matic and then submit a proof of the burn transaction on ethereum. Once the proof is verified, the user is given an ExitNFT. 

From here the user has two options. Either do a fast exit or wait for the 7 days challenge period. If the user opts for a fast exit, then the user transfer the exit token ownership to an exchange contract that gives ERC20 tokens in return. A small fees in the form of the tokens is deducted during this swap. 

The ERC20Mintable contract is a plasma security enabled contract that will ensure that the exited tokens can be withdrawn by the holder of the exit NFT only after a period of 7 days.