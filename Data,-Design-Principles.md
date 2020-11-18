Most distributed data stores can be critiqued by the [CAP Theorem](https://en.wikipedia.org/wiki/CAP_theorem) and consequently position themselves as CP or AP systems. 
The requirements that motivated dkv (as described here : [Motivation, Needs](https://github.com/flipkart-incubator/dkv/wiki/Motivation%2C-Needs)) indicate the need for Consistency vs Availability tradeoffs on a case-by-case basis. 

dkv, therefore, adheres to these data, design principles:

* Provide ability for dkv to be deployed in a manner that permits its clients to specify consistency requirements during deployment - for e.g. Raft based cluster(strongly consistent Quorum writes) vs. Master-Slave (Eventually consistent asynchronous writes) cluster.
* Provide API to read data by specifying required data consistency, for e.g. `get(K,consistency)`
