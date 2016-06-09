Discussion topics imported from PFN repo.

### Sliding step and computation timing issue

BQL should support sliding steps of windows. At the same time, it should also refine the computation timing. Possible methods are:

1. SELECT is computed every time a new tuple arrives
2. SELECT is computed only when a window is a full of tuples

  * "full" cannot be defined for time-based windows

3. SELECT is cimputed only when a window slides

  * the computation delays

Users may select the optimal timing.

We need to think of how 2 and 3 work with joins.

### Source should be able to do nothing while it doesn't have a destination

Sources doesn't have to consume resources (CPU/memory/etc) while it doesn't have output destinations. This can be implemented by passing a special Writer to GenerateStream. The Writer implements a method to notify the destination status change.

Ideally, a source or a box shouldn't run any process while it isn't (indirectly) connected to a sink.

-> This feature well be useful but cannot implement it on stream dataflow because SensorBee is adopted dynamic topology model.

### Requirements for highly available and fault tolerant operation

This is a mere note for expected requirements:

* QoS management
* Non-blocking software upgrade
  * When upgrading SensorBee, downtime should be 0 or should not cause any data loss at least.
* Backup
* Performance monitoring and alerting
* TODO: more requirements...

Some of these requirements should be implemented as a part of DIMo management tool.

For high availability and falt tolerance, the following paper may describe what we need: High-Availability Algorithms for Distributed Stream Processing.

### UPDATE STREAM?

nobu:

I sometimes want to change a BQL statement a little without rebooting SensorBee to see how its behavior changes. I can easily do it by DROP and CREATE again if the box isn't connected to any other stream or sinks. However, when the box is connected to others, there needs to be a way to update the internal of the box without disconnecting it from them.

Of course, there's a problem like schema change, though.

tgp:

I think in PostgreSQL you can do CREATE OR REPLACE VIEW only as long as the schema doesn't change; that would be a possibility.

### Output performance statistics

tgp:

To debug performance of UDFs, it would be very helpful if we had a function to output execution times of each box in a SensorBee topology. (We already have the possibility to store the processing flow's trace in every tuple, so I think the data is already available, it just needs to be collected, persisted and visualized.) I imagine a diagram that shows the average processing time (plus standard deviation etc.) of tuples per box, queue waiting time and possibly others; maybe even rendered on top of a graph

I wonder if it is also possible to get the memory usage caused by each box (in order to find memory leaks), but even it is possible to obtain that information, I think it is not readily available yet.

nobu:

We're planning to have `sensorbee top` command. So, let's disucss what information the command should output next week! This feature is very exciting to have.

### Remote SensorBee instances: Load Shedding

1. As a source:

        CREATE SOURCE hoge TYPE websocket WITH host='abc', port=8090,
          topology='foo', stream='bar';
        SELECT RSTREAM * FROM hoge [RANGE 1 TUPLES];

2. As a UDSF:

        SELECT RSTREAM * FROM remote('bar', 'foo', 'abc', 8090) [RANGE 1 TUPLES];

(yet under discussion)