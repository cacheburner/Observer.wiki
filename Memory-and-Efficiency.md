## Background
The sets of addresses *Observer* has to deal with are pretty large, some contain several hundreds of millions of records. Since this is "*sort of*" time-sensitive software (*must be ready to move funds by the next block*), finding shortcuts and maintaining a low memory footprint is essential.

*SQLite3* cannot handle concurrent access, so we have to keep the number of disk operations at a minimum. I've tried to limit disk operations by performing large queries within single or few transactions. This is risky; if something goes wrong in the middle of execution (ex. loss of power), no data will be written to disk.

## Storing Private Keys
`generate_keys.c` accesses the database a total of three times (*1 read -- 2 writes*). This is primarily thanks to the private key bloom filter.
1. Test if a key is in the *private key bloom filter*.
    * if it is, add it to the `check` array, since it might be in the database already.
    * if it is not, add it to the `update` array, as it is not in the database.
2. Insert all the keys in the `update` array into the database.
3. Query the database to see if any keys in the `check` array are in the database.
    * Find the difference between the `check` array and the result of the query. 
    * The final set is all the addresses that were *not* found in the database.
4. Insert all elements from the final set calculated in step 3.

This design prioritizes memory by offloading the `update` array first. Freeing this memory is important as it makes space for the incoming query result of **step 3**. Additionally, we only ever query the database for the addresses that we aren't sure exist, thereby avoiding expensive disk I/O.

## Downloading Addresses from S3
This feature is still fairly new, so I'm working out some kinks. As explained elsewhere, *Observer* is a collection of tools that can be used to move bitcoin from weak addresses. As a side experiment, I thought it would be interesting to find out how many weak addresses have been used since the first block.

The thing is, to build a database of all the addresses ever used, you need to parse the entire blockchain; that's around 230GB. To make matters worse, many addresses have been reused, potentially hundreds of times, so attempting to insert every address you find into a database is very naive.

To work around this (*and to make it easier for others using this software*), I parsed the blockchain and stored all the addresses in an S3 bucket with public read access. I wrote a script that can download a defined range of blocks, say from block 4000 to 5000, then saves the result as a serialized python object in the following format.
    
    obj = {"block": int, "addresses": set()}
This made it easy to run concurrent downloads, so I ran this script on different segments of the blockchain, downloading blocks from [blockchain.com](https://www.blockchain.com) in parallel on several memory-optimized Amazon EC2 instances, occasionally uploading results to S3. In total, there are close to 20GB of bitcoin addresses. To make the download and database inserts easier, I broke them up into *~500MB* files.

While each file contains unique addresses, it's unlikely that the addresses between 2+ files are unique. For example, `File A` and `File B` might have addresses in common. To combat this, I'm currently relying on `INSERT OR IGNORE ...` statements. This is not ideal, as they become much slower as the table increases, so I might have to do what I did for the private key table.


***

*More examples to come, primarily regarding generating private keys.*