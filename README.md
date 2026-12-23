# Cassandra Stress

The `cassandra-stress` tool is used for benchmarking and load testing both
ScyllaDB and Cassandra clusters. The cassandra-stress tool also supports
testing arbitrary CQL tables and queries to allow users to benchmark
their data model.

This documentation focuses on user mode as this allows the testing of
your actual schema.

## Installation

The [GitHub releases
page](https://github.com/scylladb/cassandra-stress/releases) lists every
version of `cassandra-stress`.

There are multiple ways to install [cassandra-stress]{.title-ref}
provided by ScyllaDB. Choose the method that best suits your
environment.

1. **Use Docker Image (Official Way)**
2. **Download Prebuilt Binaries**
3. **Build from Source**
4. **Build Docker Image from Source**

## Use Docker Image (Official Way)

The recommended and official way to use [cassandra-stress]{.title-ref}
is through the Docker image provided by ScyllaDB. This ensures a
consistent and ready-to-use environment.

You can pull the latest Docker image from Docker Hub:

``` shell
docker pull scylladb/cassandra-stress:latest
```

The latest tag is the image of the latest release on GitHub. To check all available tags, visit:

[Docker Hub Cassandra-Stress
Tags](https://hub.docker.com/r/scylladb/cassandra-stress/tags)

Once downloaded, you can run [cassandra-stress]{.title-ref} directly:

``` shell
docker run --rm scylladb/cassandra-stress <commands>
```

If you need to use a specific version, replace [latest]{.title-ref} with
the desired version tag:

``` shell
docker pull scylladb/cassandra-stress:3.21.1
docker run --rm scylladb/cassandra-stress:3.21.1 <commands>
```

#### Performance Penalty

When running in a Docker container, you might experience a performance penalty due to the containerization overhead. To mitigate this, you can use the `--network=host` option to run the container in the host network namespace. This option allows the container to share the host's network stack, which can improve performance.
`--security-opt seccomp=unconfined` allow unrestricted system calls inside the container mainly `ioctl`, `iopl` and `clone`.

``` shell
docker run --rm --network=host --security-opt seccomp=unconfined scylladb/cassandra-stress <commands>
```

### Download Prebuilt Binaries

You can download the prebuilt binaries directly from our GitHub
releases.

**Prerequisite**: Ensure that Java Runtime Environment (JRE) version 21
or a later LTS release, such as 25, is installed on your system.

**Using `curl`:**

``` shell
curl -LO https://github.com/scylladb/cassandra-stress/releases/latest/download/scylladb-cassandra-stress-bin-java21.tar.gz
curl -LO https://github.com/scylladb/cassandra-stress/releases/latest/download/scylladb-cassandra-stress-bin-java21.tar.gz.sha256
```

**Using `wget`:**

``` shell
wget https://github.com/scylladb/cassandra-stress/releases/latest/download/scylladb-cassandra-stress-bin-java21.tar.gz
wget https://github.com/scylladb/cassandra-stress/releases/latest/download/scylladb-cassandra-stress-bin-java21.tar.gz.sha256
```

To get an earlier release, replace `latest/download` with `download/v<version>`,
for example `download/v3.21.1`. Release v4.0.0 and earlier releases name the
files without the `scylladb-` prefix, for example
`cassandra-stress-bin-java21.tar.gz`.

The deb and the rpm install the package `scylladb-cassandra-stress`. It
replaces the `cassandra-stress` package of an earlier release. The packages
and the Docker image install the command as `cassandra-stress` and as
`scylladb-cassandra-stress`.

**Verify the download using `sha256sum`:**

The `.sha256` file holds only the checksum.

``` shell
echo "$(cat scylladb-cassandra-stress-bin-java21.tar.gz.sha256)  scylladb-cassandra-stress-bin-java21.tar.gz" | sha256sum -c
```

If the verification is successful, you will see:

``` text
scylladb-cassandra-stress-bin-java21.tar.gz: OK
```

**Unpack the archive:**

``` shell
tar -xzf scylladb-cassandra-stress-bin-java21.tar.gz
scylladb-cassandra-stress/bin/cassandra-stress version
```

Unpack a new release into an empty directory. The launcher puts every jar in
`lib/` on the module path, and the jars of two releases in one `lib/` stop
the JVM.

The releases also have a deb and an rpm package.

### JVM Options

Stress runs on generational ZGC, so a pause of the client does not show as
latency of the cluster. Java 21 before 21.0.9 and Java 22 to 24.0.1 run on G1,
because generational ZGC can crash on them
([JDK-8347564](https://bugs.openjdk.org/browse/JDK-8347564)). A machine or a
container with less than 4 CPUs or 4 GiB of memory or less also runs on G1.
There, G1 wrote more operations per second, and ZGC filled the memory of the
container. Java 25 and later also use compact object headers.
When a stress thread runs out of heap, the JVM stops and the run fails.

The launcher reads its JVM options from `conf/jvm-clients.options` and the
collector from `conf/jvm-gc.options`. The packages keep both files in
`/etc/cassandra-stress`, and an upgrade replaces them. Put your own options in
`JVM_OPTS`. A line `<min>-<max>:<option>` applies to those Java versions only.

The heap starts at 64 MiB and can grow to 85% of the memory of the machine or
the container. On ZGC, the heap keeps 1 GiB or more outside the heap for the
thread stacks, the direct buffers and the JVM. The direct buffers can grow to
256 MB.

On Linux and ZGC, the stress processes on one machine share its memory. Each
process listens on a loopback port from 39300 to 39363 and tells the others its
heap. A process counts the processes of the same user with the same memory
limit: the machine, or the same container. Every two seconds, each process sets
its soft maximum heap to 3/4 of the free memory and the heaps of the stress
processes, divided by the number of processes. Thus a new process makes the
heaps of the others smaller, and ZGC returns the memory to the system. A new
process grows only into memory that is free, so it waits for the others to
return their memory. The sharing is best effort: a process that allocates
faster than ZGC collects can grow past its soft maximum heap. Containers see
each other when they use the network of the host, as in SCT.

On G1, a workload takes a fixed heap when it starts. The heap is 1/2 of the
free memory. Above 1 GiB of free memory, it is 1/2 of the free memory less
256 MiB, and 512 MiB or more. It is at most 31 GiB. A later
process gets a smaller heap.

A heap size in `JVM_OPTS` or in `conf/jvm-clients.options` keeps that heap, and the process then only tells the
others its heap. Set the heap of every process on one machine in `JVM_OPTS`, or
of none:

``` shell
JVM_OPTS="-Xms8g -Xmx8g" cassandra-stress write n=1000000
```

An option in `JVM_OPTS` overrides the default option.

A collector in `JVM_OPTS`, such as `-XX:+UseG1GC`, replaces the default
collector.

### Build from Source

To build [cassandra-stress]{.title-ref} from source, install JDK 21 or a
later LTS release, such as JDK 25. The Gradle wrapper in the repository
downloads Gradle.

Follow these steps:

1. Clone the repository:

    ``` shell
    git clone https://github.com/scylladb/cassandra-stress.git
    cd cassandra-stress
    ```

2. Build the archives and the packages:

    ``` shell
    ./gradlew assemble
    ```

The build takes the version from the latest `v<major>.<minor>.<patch>` git
tag. A checkout of a tag builds that version. A later commit builds the next
patch version with a `-SNAPSHOT` suffix. Set `-Pversion=<version>` to build
another version. The source archive has no git history, so it holds the
version in a `VERSION` file.

The archives, the checksums, the deb and the rpm are in
[build/distributions]{.title-ref}. To run cassandra-stress from the
checkout, run `./gradlew installDist`, then `bin/cassandra-stress`.

### Build Docker Image from Source

Gradle builds the Docker image from the same jars as the archives and the
packages. It needs Docker with buildx.

1. Clone the repository:

    ``` shell
    git clone https://github.com/scylladb/cassandra-stress.git
    cd cassandra-stress
    ```

2. Build the image:

    ``` shell
    ./gradlew dockerImage
    ```

    The image is `scylladb/cassandra-stress:<version>`, also tagged `latest`.
    Set `-PdockerImage=<repository>` to use another repository name.
    To build with another version of a Scylla Java driver, add
    `-PscyllaDriver3Version=<version>` for driver 3.x or
    `-PscyllaDriver4Version=<version>` for driver 4.x.
    To use a driver build that is not released, run `mvn install` in the
    driver repository, then also add `-PmavenLocal`. See
    [docs/guides/unreleased-driver.md](docs/guides/unreleased-driver.md).

Once built, you can run the image locally using:

``` shell
docker run --rm scylladb/cassandra-stress:latest <commands>
```


## Usage

### Examples

``` console
tools/bin/cassandra-stress write n=1000000 -node 192.168.1.101 # 1M inserts to given host
tools/bin/cassandra-stress read n=10000000 -node 192.168.1.101 -o read # 1M reads
tools/bin/cassandra-stress write -node 192.168.1.101,192.168.1.102 n=10000000 # 10M inserts spread across two nodes
tools/bin/cassandra-stress help -pop # Print help for population distribution option
```

Or run it in a container, please don't miss the quotes around the command line:

``` console
docker run scylladb/cassandra-stress 'cassandra-stress write n=100000 -node 1.2.3.4'
```

Or use the container interactively:

``` console
docker run --rm -d --name c-s -it --entrypoint=/bin/bash -i scylladb/cassandra-stress:latest
docker exec -it c-s /bin/bash
```

There are several operation types:

* write-only, read-only, and mixed workloads of standard data
* write-only and read-only workloads for counter columns
* user configured workloads, running custom queries on custom schemas
* The syntax is cassandra-stress \<command\> \[options\]. If you want
    more information on a given command or options, just run
    cassandra-stress help

### Commands

* read: Multiple concurrent reads - the cluster must first be populated by a write test
* write: Multiple concurrent writes against the cluster
* mixed: Interleaving of any basic commands, with configurable ratio and distribution - the cluster must first be populated by a write test
* counter_write: Multiple concurrent updates of counters.
* counter_read: Multiple concurrent reads of counters. The cluster must first be populated by a counterwrite test.
* user: Interleaving of user provided queries, with configurable ratio and distribution.
  See <http://www.datastax.com/dev/blog/improved-cassandra-2-1-stress-tool-benchmark-any-schema>
* help: Print help for a command or option
* print: Inspect the output of a distribution definition

### Primary Options

* `-pop`: Population distribution and intra-partition visit order
* `-insert`: Insert specific options relating to various methods for batching and splitting partition updates
* `-col`: Column details such as size and count distribution, data generator, names, comparator and if super columns should be used
* `-rate`: Thread count, rate limit or automatic mode (default is auto)
* `-mode`: CQL driver and connection options. `-mode cql3 native` uses the Java driver 4.x, which is the default. `-mode cql3 3x` uses the Java driver 3.x. Driver 3.x is deprecated, and a future release removes it. `requestTimeout=` limits the whole request on driver 4.x, retries included, and each attempt on driver 3.x.
* `-errors`: How to handle errors when encountered during stress
* `-sample`: Specify the number of samples to collect for measuring latency
* `-schema`: Replication settings, compression, compaction, etc.
* `-node`: Nodes to connect to. Set `datacenter=` when the cluster has more than one datacenter, so that every run uses the same local datacenter.
* `-log`: Where to log progress to, and the interval at which to do it
* `-transport`: Custom transport factories
* `-port`: The port to connect to cassandra nodes on
* `-sendto`: Send this command to a stress server at `host` or `host:port` (the default port is 2159)
* `-graph`: Graph recorded metrics
* `-tokenrange`: Token range settings

## User mode

User mode allows you to use your stress your own schemas. This can save
time in the long run rather than building an application and then
realising your schema doesn't scale.

### Profile

User mode requires a profile defined in YAML. Multiple YAML files may be
specified in which case operations in the ops argument are referenced as
specname.opname.

An identifier for the profile:

``` cql
specname: staff_activities
```

The keyspace for the test:

``` cql
keyspace: staff
```

CQL for the keyspace. Optional if the keyspace already exists:

``` cql
keyspace_definition: |
CREATE KEYSPACE stresscql WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor': 3};
```

The table to be stressed:

``` cql
table: staff_activities
```

CQL for the table. Optional if the table already exists:

``` cql
table_definition: |
CREATE TABLE staff_activities (
name text,
when timeuuid,
what text,
PRIMARY KEY(name, when, what)
)
```

Optional meta information on the generated columns in the above table.
The min and max only apply to text and blob types. The distribution
field represents the total unique population distribution of that column
across rows:

``` cql
columnspec:
- name: name
  size: uniform(5..10) # The names of the staff members are between 5-10 characters
  population: uniform(1..10) # 10 possible staff members to pick from
- name: when
  cluster: uniform(20..500) # Staff members do between 20 and 500 events
- name: what
  size: normal(10..100,50)
```

Supported types are:

An exponential distribution over the range \[min..max\]:

``` cql
EXP(min..max)
```

An extreme value (Weibull) distribution over the range \[min..max\]:

``` cql
EXTREME(min..max,shape)
```

A gaussian/normal distribution, where mean=(min+max)/2, and stdev is
(mean-min)/stdvrng:

``` cql
GAUSSIAN(min..max,stdvrng)
```

A gaussian/normal distribution, with explicitly defined mean and stdev:

``` cql
GAUSSIAN(min..max,mean,stdev)
```

A uniform distribution over the range \[min, max\]:

``` cql
UNIFORM(min..max)
```

A fixed distribution, always returning the same value:

``` cql
FIXED(val)
```

If preceded by \~, the distribution is inverted

Defaults for all columns are size: uniform(4..8), population:
uniform(1..100B), cluster: fixed(1)

Insert distributions:

``` cql
insert:
# How many partition to insert per batch
partitions: fixed(1)
# How many rows to update per partition
select: fixed(1)/500
# UNLOGGED or LOGGED batch for insert
batchtype: UNLOGGED
```

Currently all inserts are done inside batches.

Read statements to use during the test:

``` cql
queries:
   events:
      cql: select *  from staff_activities where name = ?
      fields: samerow
   latest_event:
      cql: select * from staff_activities where name = ?  LIMIT 1
      fields: samerow
```

Running a user mode test:

``` cql
cassandra-stress user profile=./example.yaml duration=1m "ops(insert=1,latest_event=1,events=1)" truncate=once
```

This will create the schema then run tests for 1 minute with an equal
number of inserts, latest_event queries and events queries. Additionally
the table will be truncated once before the test.

The full example can be found here yaml

Running a user mode test with multiple yaml files:

```shell
cassandra-stress user profile=./example.yaml,./example2.yaml duration=1m “ops(ex1.insert=1,ex1.latest_event=1,ex2.insert=2)” truncate=once
```

This will run operations as specified in both the example.yaml and
example2.yaml files. example.yaml and example2.yaml can reference the
same table although care must be taken that the table definition is
identical (data generation specs can be different).

### Graphing

Graphs can be generated for each run of stress.

![image](example-stress-graph.png)

To create a new graph:

``` cql
cassandra-stress user profile=./stress-example.yaml "ops(insert=1,latest_event=1,events=1)" -graph file=graph.html title="Awesome graph"
```

To add a new run to an existing graph point to an existing file and add
a revision name:

``` cql
cassandra-stress user profile=./stress-example.yaml duration=1m "ops(insert=1,latest_event=1,events=1)" -graph file=graph.html title="Awesome graph" revision="Second run"
```

## Acknowledgments

This project is derived from the [Apache Cassandra](https://cassandra.apache.org/) project, specifically the [cassandra-stress tool](https://github.com/apache/cassandra/tree/trunk/tools/stress). We are grateful to the Apache Cassandra community for their excellent work in creating and maintaining this powerful benchmarking and load testing tool. The original cassandra-stress tool has been invaluable for testing Cassandra clusters, and this fork extends that functionality to provide enhanced support for ScyllaDB while maintaining compatibility with Cassandra.

For more information about the upstream project, visit:
- [Apache Cassandra GitHub Repository](https://github.com/apache/cassandra)
- [Apache Cassandra Website](https://cassandra.apache.org/)

© 2016, The Apache Software Foundation.

Apache®, Apache Cassandra®, Cassandra®, the Apache feather logo and the Apache Cassandra® Eye logo are either registered trademarks or trademarks of the Apache Software Foundation in the United States and/or other countries. No endorsement by The Apache Software Foundation is implied by the use of these marks.
