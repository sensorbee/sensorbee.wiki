TODOs imported from PFN's discussion note.

### Perform expression simplification

Right now, the parsed expressions are converted into evaluators as is, without any optimization. However, we could do some optimizations where constants are involved (do computations at statement compile time) in order to save function calls.

In the focus of this issue, I think we should compute all foldable expressions at (statement) compile time.

### List topologies and nodes in a topology

sensorbee shell should support listing topologies and nodes. It should be something like `SHOW TABLES` or `\d` in psql.

### Log stacktrace on panic

Stacktrace of panic in a goroutine can be logged a little cleanly with logrus. So, it should be logged on recovery.

### Use a better buffer data structure

The slice of tuples was replaced by a list in BQL executor, but as discussed there this should be possible with no memory allocation and constant append/remove using a ring buffer etc.

### Blob conversion from string and array

nobu:
I think the current specification of casting is fine. So, I just want to have UDFs which convert a string or an array to a blob.

For a string, I want to have a UDF which just performs []byte(str) in Go. For an array, the UDF converts it to []byte and results in an error when the array contains a value which is not an integer (float having an integer value should be valid) or is an integer but it's less than 0 or greater than 255.

### defaultDynamicTopology.Stop doesn't stop when it has a cycle

nobu:
When defaultDynamicTopology has a cycle, graceful stop doesn't work. To solve this problem, defaultDynamicTopology should have graph management capability.

I think just forcing a topology to stop after timeout is fine in the first version. "ForceStop" can be provided as the combination of disabling graceful stop mode and sending a stop signal in core.dataSources.

### Remove existing golint errors

Just do it.

### Kind BQL parse error reporting

Parse errors should be more user-friendly. Creating a rule for every word may solve this problem because a parser can track what it has parsed so far.

### Dynamic parallelism customization

core.dataSources should be able to change parallelism dynamically. It'd be useful when a user wants to accelerate a Box which became a bottle-neck of the topology in the production environment.

### Parameter validator

Failing on passing correct parameters is one of the most painful configuration process. If the parameter validation error reporting is terrible, we'll lose lots of users. SourceCreator and SinkCreator should be able to validate their parameters somehow and to return very kind validation error reporting for users.

It can be done in some ways:

1. Provide `type Validator interface` which has a method to validate params. If a Creator implements the interface, validation can be performed.
2. Provide a schema for parameters.

### Real UDAF

nobu:

Currently, UDAFs are implemented on UDF interface. Although it's a very handy approach to introduce aggregates, it isn't as efficient as it could be. I don't think it's the right timing to implement UDAF interface at the moment, but we should think about it soon.

Its interface can be something like below (this is not a final decision and it's just an example):

```
type UDAF interface {
  Add(id int64, d data.Map) error
  Remove(id int64) error
  Result() data.Value
}
```

Pros of having UDAF interface is that:

* Some algorithms can be very efficient if tuples are processed in FIFO order.
    * For example, min/max can be implemented O(1) amort.
* Semantic load shedding can be provided.

Because existing UDAFs defined on UDF can easily be wrapped by UDAF, we can introduce this new interface without breaking compatibility.

tgp:
I agree that this is a nice thing to have because we don't need to store an array with all values in that group, but can just pass in one value after another (and we can also parallelize this in some cases).

A thing to keep in mind: If we want sorted aggregate input (`SELECT array_agg(x ORDER BY y) FROM ...`) then we need to build an array anyway (I think), so in the backend we may have to implement both methods.

nobu:
(Just a memo) We can probably support something like push down, which allows a UDAF to manage the order by itself instead of passing all tuples everytime. Then, a UDAF using FPGA or GPU can manage their RAM efficiently.

### pid file

It's better to have an option to generate a pid file for *nix systems.

tgp:

I wanted to handle this issue, but I don't know if we actually need the feature. As far as I understand, traditional UNIX daemons have flags to daemonize or run in the foreground, plus parameters to set the PID file, as described in this issue.
However, current service managers (e.g., systemd, start-stop-daemon, supervisord, runit, also docker) seem to execute binaries in the "run in the foreground" mode and write the PID file (if needed at all) themselves. I think that if we add a PID option, we seem to support a run mode that requires a whole lot more functionality (like --daemon etc.), maybe more than we would like to add.

### Visualize processing graph

tgp:

I received a request to visualize the processing graph of SensorBee using graphviz etc. to understand which data is flowing where. I could imagine some pretty nice graph, like which column flows into which other column, but even if it is just on the stream level (no columns) it may be nice to have.

However, I don't know if this is actually helpful for debugging and how high the priority for this is, just creating the issue for reference and discussion.

### Get helper for data.Map

nobu:

We want to have a helper function to do the following:

```
if v, err := m.Get(path); err != nil {
  return nil, good_error_information
} else if specificTypeValue, err := data.To/AsT(v); err != nil {
  return nil, very_good_error_information
} else {
  return specificTypeValue, nil
}
```

notes:

* This feature should be provided as functions, not methods.
* We have to provide two functions for each type: a function for required keys and a function for optional parameters.
* The caller should be able to distinguish an error that the key is not found from other errors.
* A error **eventually** needs to include the path in its message.

  * currently not sure who add the information at where.