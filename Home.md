### dkv

A fast & scalable distributed KV store built to suit different data consistency, availability and durability needs.


Provides the following list of features:

* Multi-DC deployment - supports deploying a cluster across multiple data centres, replicating data across nodes using [Raft](https://raft.github.io/) consensus
* Tunable consistency for Data reads - Linearizable, Sequential, Eventual