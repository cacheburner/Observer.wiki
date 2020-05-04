## Background
The sets of addresses *Observer* has to deal with are pretty large, some contain several hundreds of millions of records. Since this is (*sort of*) time-sensitive software (*must be ready to move funds by the next block*), finding shortcuts and maintaining a low memory footprint is essential.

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

## Downloading Addresses from S3 (DEFUNCT: read below for details)
This feature is still fairly new, so I'm working out some kinks. As explained elsewhere, *Observer* is a collection of tools that can be used to move bitcoin from weak addresses. As a side experiment, I thought it would be interesting to find out how many weak addresses have been used since the first block.

The thing is, to build a database of all the addresses ever used, you need to parse the entire blockchain; that's around 230GB. To make matters worse, a lot of addresses have been reused, so trying to insert every address you find into a database would be incredibly slow.

To get around this, I parsed the blockchain and stored all the addresses in an S3 bucket with public read access. My script downloads a range of blocks, ex. from block 4000 to 5000, then saves the result as a serialized python object in the following format.
    
    obj = {"block": int, "addresses": set()}
This made it easy to run concurrent downloads, so I used a few [memory-optimized EC2](https://aws.amazon.com/ec2/instance-types/r5/) instances to download 50k blocks in parallel from [blockchain.com](https://www.blockchain.com). Occasionally, they would upload the results to S3. In total, there are nearly 19GB of bitcoin addresses. To make the download and database inserts easier, I broke them up into *~500MB* files.

While each file contains unique addresses, it's unlikely that the addresses between 2+ files are unique. For example, `File A` and `File B` might have addresses in common. I'm currently relying on `INSERT OR IGNORE ...` statements to deal with this, but it's not really ideal. As the table size increases, the inserts become much slower.

## Removing S3 Download Feature
I recently learned that my AWS account has been suspended :/

Apparently, I was getting charged for storing more data than was allowed in S3's free tier (well, something like that). To avoid other fees, I'm going to delete the bucket (which had well over 70GB of binary data and sql queries!) and close the aws account.

Before I do that, I want to write out how the entire blockchain download/parsing process worked.

### Downloading the blockchain
My first plan was to use some json-rpc calls to the Bitcoin Core daemon. I figured this would be the quickest and most reliable way to access the block data since all block data would already be locally stored in a LevelDB database. Unfortunately, I couldn't even test this method, since my SSD ran out of space while downloading the blockchain.

To work around this, I used [blockchain.com's](https://www.blockchain.com/api/blockchain_api) blockchain API to download and parse blocks. Since I couldn't get access to a good network, I ran several EC2 instances which concurrently downloaded and parsed different (*non-overlapping*) segments of the blockchain. Running these scripts in parallel on machines with double the RAM and a 10x faster network connection meant the entire data preparation process was reduced from over a month down to just 2 days.

Each running process would download and parse about 50k blocks for their addresses, then store them in a Python set. This upper limit was put in place to avoid running out of memory, and since the EC2 instances were not optimized for storage, the scripts would occasionally upload the address sets to an S3 bucket.

The addresses were then added into massive SQL insert queries and kept on S3, so anyone who ran *Observer* had the option to download and store some +525 million used bitcoin addresses.