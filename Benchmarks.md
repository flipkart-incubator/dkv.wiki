### Backing data store
[RocksDB](http://rocksdb.org/) and [Badger](https://github.com/dgraph-io/badger) were evaluated as backing data stores for dkv. Additionally [Redis](https://redis.io/) was also evaluated as an out-of-process co-located data store, more for benchmarking purposes rather than as a true backend.

Benchmarking results that lead to data store choices for dkv are captured here : [RocksDB, Badger, Redis benchmarks](https://docs.google.com/spreadsheets/d/1Y7yk1jifdh7mFhzf4kbQlWrRfxepurz0REw9rSrCvdQ/edit?usp=sharing)

dkv currently supports/uses RocksDB & Badger in these runtime modes:
* RocksDB - for all Master(Raft Leader and Follower) nodes for its bin log and CDC support. It may optionally be used for Slave nodes too.
* Badger - for all Slave nodes, optionally in diskless (i.e. in-memory only) mode too.