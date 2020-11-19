dkv is designed with following principles, capabilities:

* Ability to distribute copies of data across cluster members. This data distribution is for two primary purposes:
    * Improve data durability guarantees by having multiple copies of data, made consistent using consensus protocols.
    * Scale read throughout of data by replicating to multiple Follower(s)(typically across DCs) that are used for reads or promoted to Leader, and Slave(s) used primarily to serve reads. 
* A simplified runtime that combines into a single OS process concerns like Service interface, storage, replication mechanism (using distributed consensus).
* Ability to incrementally add additional features like Sharding, Data Structures - e.g. queues as the system evolves
* Efficient API interface for remote clients(using [gRPC](https://grpc.io/)) and network abstraction sidecar processes(using [Envoy](https://www.envoyproxy.io/)).

### Data flow design for Put, Get requests

<img src="https://github.com/flipkart-incubator/dkv/raw/master/docs/design.png">