##  Overview of community points contracts

So first of all there has to be an understanding of the concept of community points. Basically a particular subreddit is called a community and users who contribute to these subreddits by posts and comments get rewarded with community points. These community points actually refer to the ERC20 token contract that will be deployed on Matic. The contract is called the SubredditPoints contract. 

So community points earned by the users can be used by them to purchase special memberships in the subreddit. These memberships give them access to special premium features on the subreddit community. Also they can award these points to users who contribute good posts and comments. 

So, in the interval of every month, reddit evaluates the karma points earned by each user in the subreddit and submits the list to the community. The subreddit community can either accept the list or vote to make a change in the list. Once the list is finalised, the users can start claiming their community points which are actually tokens. 

So this is done by submitting a signature from reddit to the distribution contract. The distribution contract verifies the signature and mints the tokens. Only the distribution contract can call the mint function of the subreddit token contract. 

Users can then subscribe to special memberships by interacting with the Subscription contract that burns the tokens in return of giving a special membership to the user. 

Users can also choose the enable a renewable option which ensures that the memberships are automatically renewed at the end of each membership period. These community points can also be transferred to other users in the subreddit community. And also these points have a major role in deciding the votes submitted by the users. Voting is done to finalise the community points token distribution list. 


## Execution plan details

Initially the contracts has to be deployed on mumbai testnet. The web3 interaction methods have to be created and then the complete flow explained above in the overview section is simulated by writing a script that calls these web3 methods. The next steps is creating API's that will allow the users to interact with these contract from a very simple UI. Parallely, we need to develop a dashboard that shows the analytics of the contracts performance on matic. 

The subreddit token contract deployed on matic will be "manually" mapped to the corresponding contract on ethereum. 

When the users need to exit their community points token from matic, they need to burn their tokens on Matic and then submit a proof of the burn transaction on ethereum. Once the tx is confirmed, the ERC20 tokens are minted on the Subreddit token contract on ethereum. The user is given an exit NFT. 

Here the user has two options. Either do a fast exit or wait for the 7 days challenge period. If the user opts for a fast exit, then the user transfer the exit token ownership to an exchange contract that gives ERC20 tokens in return. A small fees in the form of the tokens is deducted during this swap. The exchange contract which is the current owner of the exit token can then get the minted tokens once the challenge period is over.