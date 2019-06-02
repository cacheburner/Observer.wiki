# Welcome to the Observer wiki!

> Details of the code will be added in the coming weeks, for now, a basic overview of what the plan is should be enough. At the bottom of the page is a quick tutorial on how to add or remove methods for turning seeds into private keys.

Eventually, Observer will be fragmented into three programs. 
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

## Making Private Keys
There are two methods for making private keys right now, both take the seed and fill it with '0's until it's 32 characters long (private keys are 32 bytes). 

So if we have the seed `satoshi`, our private keys will be `0000000000000000000000000satoshi` and `satoshi0000000000000000000000000`. The first private key has a P2PKH address of `1L8qQTDTbcTVQVBQAY1D4NueNZ9jpCveTd`, the second `16TQV9Wnnkben4CyvgWRTBhPoSSQc39qxy`. 

The private keys were very similar but their resulting addresses are vastly different, you can add more seed -> private key methods very easily, you just need to know a bit about C. 

### Adding/removing seed->private key methods
In `keys.h`, there is a macro called `PRIVATE_KEY_TYPES`, it refers to the number of private keys we generate from any given seed.

To **add** methods for turning a seed into a private key
1. Increment `PRIVATE_KEY_TYPES`
2. Write a function (in `key_funcs.c`) that does the conversion (an example is `front_pad_pkey()`). *Note, prototype must adhere to `priv_func_ptr`*
3. Add it to `priv_gen_functions`

To remove a method for turning a seed into a private key
1. Decrement `PRIVATE_KEY_TYPES`
2. Remove it from `priv_gen_functions`

Easy right? Just write a function that takes a seed and turns it into 32 characters (really 256 bits, since private keys are numbers).

## Important note about the Array struct
`struct Array` is a modified array that stores pointers to `struct key_set`s. You can find it's definition in `keys.h`, but what you won't find there is the following important message. 

When we call `free_Array`, our intention is to essentially destroy all key_sets held within the array. We do this because we no longer need it, and hoarding memory is bad, however, *there can be unintended consequences if you don't understand this data structure*. Let's say you have two Arrays:
* `old`
* `new`

Assume your goal is to move all the elements of `old` into `new`, this is pretty easy, all we have to do is iterate over each element in `old.array` and call `push_Array(&new, old.array[current_index]);`, right? That wasn't too bad, and now that we're done with `old` we should free it, so we call `free_Array(&old);`.

The thing is, both `old.array` and `new.array` store pointers to heap allocated `key_sets`, they don't actually store the `key_sets` themselves, just references to them. When we free `old`, we free all the elements in it as well, the catch is that `new` stores **the exact same references**, so we've essentially lost all the records in `new` as well.

### Well now what?
This happened because I wanted to save space. The `key_set` struct is a lot bigger than pointer, so I thought storing multiple copies on the heap would be dangerous (considering how many `key_sets` I assumed would be on the heap). Luckily, to fix this issue, we can just free `old` without freeing the elements in it, since they will eventually be deallocated when we call `free_Array(&new);`.

*There are* cases when you can't free `old` until you're done with `new`, for example, if `new` is a subset of `old`. In this case, your best bet is to free `new.array`, and then call `free_Array(&old)`, since `old` is the greater set.
