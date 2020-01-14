Weekly Pickup will select major product updates from [GitHub](https://github.com/vesoft-inc/nebula) issues and pr for you. Welcome to follow us on [GitHub](https://github.com/vesoft-inc/nebula) so that you'll be the first to know our latest updates.

## Pick of the 52nd Week in 2019

- Optimization of the pushing down filters. Label: `optimization`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/947)
- Supporting for obtaining the metrics of the graphd. Label: `Graph`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/1451)
- Supporting Clang compiler for Ubuntu. Label: `compiling`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/1484)

## Pick of the 1st Week in 2020

* Simplified the compiling, supporting most Linux systems with kernels above 2.6.32, e.g.CentOS 6/7/8, Debian 7/8/9 and Ubuntu 16.04/18.04/19.04. https://github.com/vesoft-inc/nebula/pull/1332
* `dump_tool`: Dump vertices or edges with specified conditions   https://github.com/vesoft-inc/nebula/pull/1479
* Supporting setting meta heartbeat by updating parameter `heartbeat_interval_secs` https://github.com/vesoft-inc/nebula/pull/1540
* Get `git_info_sha`, the commit ID of the binary with the command `curl http://ip:port/status` https://github.com/vesoft-inc/nebula/pull/1573

## Pick of the 2nd Week in 2020

- Nebula Graph UI 1.0 Under Inner Test

You can use the GUI to connect **Nebula Graph** services, create schema, import data and explore your graph. Try our GUI in the [GitHub Repository](https://github.com/vesoft-inc/nebula-web-docker). Please refer to GUI [tutorial](https://github.com/vesoft-inc/nebula-web-docker/blob/master/nebula-graph-studio-user-guide.md) on details.

- Support Creating Tag/Edge Index

Implemented index in storage and query engine so you can create index for tag/edge. Currently supported index management operations are `SHOW INDEX`, `DESCRIBE INDEX` and `DROP INDEX`. Please refer to code pr for details. [https://github.com/vesoft-inc/nebula/pull/1360](https://github.com/vesoft-inc/nebula/pull/1360), [https://github.com/vesoft-inc/nebula/pull/1459](https://github.com/vesoft-inc/nebula/pull/1459), [https://github.com/vesoft-inc/nebula/pull/1598](https://github.com/vesoft-inc/nebula/pull/1598)

![image](https://user-images.githubusercontent.com/56643819/72133229-e1e4f180-33bb-11ea-95a2-79e3466bb5f4.png)

- `Schema`: Keyword `IF EXISTS` is supported when drop tag/edge-type/space. This keyword automatically detects if the corresponding tag/edge-type/space exists. If it exists, it will be deleted. Otherwise, no tag/edge-type/space is deleted. https://github.com/vesoft-inc/nebula/pull/1505
- `Data import`: Supported asynchronous import, hash and uuid functions in Spark Writer. https://github.com/vesoft-inc/nebula/pull/1405
