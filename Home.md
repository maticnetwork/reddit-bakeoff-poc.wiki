
### Beginner
* [Overview of Reddit Community Points](./Overview)
* [What does the user flow look like?](./User-Flow)

### Technical Understanding

* [Setting up the repository locally]()
* [Performing benchmark testing]()
* [Testing results]()
* [Understanding Matic's architecture]()
* [Fast Exit: Understanding Liquidity Provider and Interest Rates](./Fast-Exits)

### FAQs

* Plasma
  * **What is a Plasma framework**?
    
    Plasma is a framework for building scalable decentralized applications. It was proposed by Vitalik Buterin and Joseph Poon to tackle Ethereum’s scaling needs. There are many different flavors of Plasma, namely — MVP(Minimum Viable Plasma), MoreVP, Cash etc. Matic's implementation of Plasma is Account based MoreVP.
    
    Read more [here](https://medium.com/matic-network/finer-details-of-matics-plasma-implementation-d3caecdfb7f1)
  * **Why did Matic choose Plasma**?

    The main design consideration being — not everyone needs to process every transaction on the blockchain.
    Matic's Plasma follows a model similar to Plasma MoreVP, but is an account-based implementation compared to the other UTXO-based implementations. The sidechain is EVM-compatible
    What this means for the developer is, the experience they are already familiar with on Ethereum is what they can 
* Exiting from Matic
  * How can I get my asset on Main chain?
  * What is burn proof?
  * What is an ExitNFT?
  * What is a Challenge Period?
  * Can I bypass Challenge Period?
* Fast Exits
  * What are Fast Exits?
  * What happens to the swapped NFT?
  * What risk is the Liquidity Provider exposed to?
  * What is the incentive for the Liquidity Provider?


