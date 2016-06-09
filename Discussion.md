Discussion topics imported from PFN repo

### Source should be able to do nothing while it doesn't have a destination

Sources doesn't have to consume resources (CPU/memory/etc) while it doesn't have output destinations. This can be implemented by passing a special Writer to GenerateStream. The Writer implements a method to notify the destination status change.

Ideally, a source or a box shouldn't run any process while it isn't (indirectly) connected to a sink.

-> This feature well be useful but cannot implement it on stream dataflow because SensorBee is adopted dynamic topology model.

### Requirements for highly averable and fault tolerant operation

This is a mere note for expected requirements:

* QoS management
* Non-blocking software upgrade
  * When upgrading SensorBee, downtime should be 0 or should not cause any data loss at least.
* Backup
* Performance monitoring and alerting
* TODO: more requirements...

Some of these requirements should be implemented as a part of DIMo management tool.

For high availability and falt tolerance, the following paper may describe what we need: High-Availability Algorithms for Distributed Stream Processing.