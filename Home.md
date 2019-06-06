# Welcome to the Observer wiki!

The goal of this wiki is to be a good place to get you up to speed on how this software works and what it can do.
It's still a work in progress and I'm currently more focused on building the functionality and making it run as fast as possible.

*This first page gives a brief overview of what the final project should look like.*

## Part 1 - Generating Addresses
The program currently under development can generate and store key sets (private key, seed, and 3 bitcoin address types) in a database by taking ASCII text "seeds" as inputs and turning them into private keys through 1+ method(s). I'll explain how seeds become private keys, since it is not bitcoin-specific, after parts 2 and 3.

## Part 2 - Watching Addresses with Funds
The second program to be built will take all bitcoin addresses that have ever or currently have bitcoin associated with them and add them to a bloom filter to see if Observers database contains the private key to any of them. Additionally, this program will continuously watch the bitcoin network for new addresses to add to the bloom filter. 
### Implementation
I haven't decided whether this program will scan the UTxO set using Bitcoin Core's JSON-RPC API or if I should take the easy route and have it read all tx outputs from blocks indexed by block explorers like blockchain.com. At the moment, I like the first option better because it adheres to the motto of "Don't trust, verify" that's deeply ingrained in both cryptography and bitcoin, however, not many people run full nodes, so it might be better to trust reputable block explorers.

## Part 3 - "Borrowing Bitcoin"
I haven't put much thought into this one yet, but on the incredibly small chance that this software ever discovers a key, I'd like to offer the owner a reliable and open method of transferring the ownership to a more secure address. 

From what I've read online, if you find the private key to an address with bitcoin on it, you can do whatever you like since you're technically the (co)owner. In some cases, the bitcoin you found could have been forgotten or lost (*not uncommon!*), in which case you'd be bringing it back into circulation. That's nice and all, but at the end of the day, you're still just **guessing someone else's bank password correctly and deciding to move their funds on a network where transactions are forever irreversible**. 

> Well when you put it that way it sounds like stealing

Yup. Lets not do that.

**Another option**: 
1. If Observer discovers a private key to address **X**, which has funds, those funds will be transferred to a secure address we can call **Y** (we control this address). 
2. Once this occurs, an Ethereum smart contract will be deployed, and when certain conditions are met, the funds will be sent to a new bitcoin address called **Z**. 
3. The condition that executes the smart contract could be something along the lines of

    `sign a message with the private key of X and provide address Z.`

If the user interacting with the contract manages to execute it, the Bitcoin that we technically "stole" from **X** will be sent to *supposedly* the original owner at a new secure address **Z**. 

> Why move the bitcoin in the first place?

Because it's fun, and cool, and if we don't move it, someone else will come along and do it eventually. At least this way we can offer the owner a chance to claim it.
