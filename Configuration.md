## Overview

FrugalOS is configured by two ways below:

1. Passing command line arguments.
2. Creates a configuration file and specifies it as a command line argument.


## How configuration values are determined

FrugalOS determines configuration values by the following steps:

1. Reads a configuration file if it is specified.
2. Overrides the configuration values specified at step 1 by command line arguments.


## Configures FrugalOS using a configuration file

FrugalOS can read a YAML file as a configuration file and the format of a configuration file is the following.

The symbol `.` between strings means that keys are nested. See https://yaml.org/type/index.html if you are not familiar with YAML types.


### Custom type definitions

For convenience, we introduces some custome types not defined in the YAML specification.

* `duration`(map) - a span of time.
    * `secs`(int) seconds part of a duration
    * `nanos`(int) nanoseconds part of a duration

### A list of configuration values

#### `frugalos.data_dir`(str)
    
The path to a directory into where all FrugalOS system data are stored.

#### `frugalos.log_file`(str)

The path to a log file.

#### `frugalos.loglevel`(str)

One of `debug`, `info`, `warning`, `critical` and `error`.

#### `frugalos.max_concurrent_logs`(int)

The max size of a queue used in `slog`. See `slog` for more details.

#### `frugalos.daemon.executor_threads`(int)

The total number of threads used in FrugalOS.

#### `frugalos.daemon.sampling_rate`(float)

The rate of sampling jaeger. For example, `0.1` means 10% of all metrics. 

#### `frugalos.daemon.stop_waiting_time`(duration)

How long to wait after receiving a stop request.

#### `frugalos.http_server.bind_addr`(str)

The bind address for a HTTP server.

#### `frugalos.rpc_server.bind_addr`(str)

The bind address for a RPC server.

#### `frugalos.rpc_server.tcp_connect_timeout`(duration)

How long to wait on connecting to a peer before aborting the attempt.

#### `frugalos.rpc_server.tcp_write_timeout`(duration)

How long to wait on writing data to a peer before aborting the attempt.

#### `frugalos.segment.mds_client.put_content_timeout`(int)

TBD

## Example

```yaml
---
frugalos:
  data_dir: ""
  log_file: ~
  loglevel: critical
  max_concurrent_logs: 30
  daemon:
    executor_threads: 3
    sampling_rate: 0.1
    stop_waiting_time:
      secs: 5
      nanos: 0
  http_server:
    bind_addr: "127.0.0.1:2222"
  rpc_server:
    bind_addr: "127.0.0.1:3333"
    tcp_connect_timeout:
      secs: 8
      nanos: 0
    tcp_write_timeout:
      secs: 10
      nanos: 0
  segment:
    mds_client:
      put_content_timeout: 32
```
