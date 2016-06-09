Discussion topics imported from PFN repo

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