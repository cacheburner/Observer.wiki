*Observer* requires access to a bitcoin node capable of storing both unconfirmed transactions as well as Unspent Transaction Outputs. At first glance, Bitcoin Core seemed like a good fit, since it has a helpful JSON-RPC interface that could provide the necessary data, however, there are some disadvantages too.

## What's Needed?
For this software to move funds *fast*, we need to catch new transactions before they get into blocks. Every new transaction is added to a node's *mempool* after it has been validated. The transaction sits there until it's collected and added to a block by a miner.

We want to decode transactions as they enter the mempool and check if we *own* the output address. For example, Briar wants to send Kai 1 BTC, however, Kai's private key is so weak that we've managed to generate it at some point in the past. When Briar sends the bitcoin to Kai, the transaction is broadcast to Briar's peers, they validate it and add it to their individual mempools. Once *Observer* finds Briar's transaction, it determines it owns the output address and creates an unlocking script to spend the unconfirmed funds. At this point, we can spend the output, however it *relies* on an unconfirmed input. In the end, our transaction might be in the same block as Briars.

## Why use Blockchain's API over Core's?
First of all, most people aren't running a full node. They take up a lot of space and bandwidth is always an issue. I switched to blockchain's api because they offer a real-time *unconfirmed transaction streaming* service using WebSockets.

Bitcoin Core has a few RPC calls that could definitely provide the same or at least similar information about the mempool, however there are a few limitations.
1. Mempool size varies according to your memory capacity.
    * I would imagine that blockchain's capabilities are greater than mine, so they have a larger mempool.
2. Bitcoin Core has `getrawmempool`, `decoderawtransaction`, etc.
    * If we used Core's RPC interface, we wouldn't get a stream of new transactions, we'd have to constantly ask for the entire mempool.

This second point is the deal-breaker. Calling `getrawmempool` and getting batches just isn't ideal. We'd have to guess how often blocks are mined, meaning we could easily miss transactions. Another issue is that we might waste time (and energy) by reparsing the same transactions multiple times, for example: 

    Scanning the mempool 3x during a "new block race", get the same transactions + new transactions 3x 

To avoid this, we'd have to store the RPC response somewhere, which is a lot of unnecessary work. 
The benefits of a stream of transactions are that we never see the same transaction, we can keep a very low memory footprint by discarding transactions we can't do anything about, and as long as the code is running we won't miss any transactions.

We could modify Core's behaviour to get similar functionality to blockchain's service, but I'm not familiar with the codebase or C++. Besides, they've already built it.

## Libwebsocket
I'd like handle the socket connection with LWS, it's just I'm having issues compiling their example client. I think once it's built it'll be pretty easy to set up the socket connection. Further, I already have a design in mind for quickly handling the decoding of transactions as well as comparing the output addresses to my own datasets.