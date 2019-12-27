![Weekly Pickup](https://user-images.githubusercontent.com/56643819/69411498-0ae7ef00-0d48-11ea-87fd-d0ddad4dcdf4.png)

> Every Friday Nebula broadcasts weekly highlights for you. Weekly highlights consist of events of the week, user questions, product updates and recommended reading.

This week marks the 52nd, i.e. the last working week in 2019. Come and see what's new in **Nebula Graph** for this week.

### Events of the Week

- [Nebula in 2019](https://zhuanlan.zhihu.com/p/99685812)

2019 is the last year of the second decade of the 21st century and the birth year of **Nebula Graph**. In May 2019, we open sourced and shared our thoughts on graph databases with enthusiasts both at home and abroad on our [GitHub](https://github.com/vesoft-inc/nebula) community. In the year of 2019, our team has grown from the initial 4 to the current 30. With the efforts of the community and our team, **Nebula Graph** has gone through a process from 0 to 1, from alpha to v1.0.0-rc2. We are always on our ways to be better.

- [Nebula Graph 2019 Carnival](https://www.huodongxing.com/event/1523931376511)

The **Nebula Graph** 2019 Carnival is a summary of 2019. It is also a "Meetup" of graph databases. You can learn both the graph database industry and **Nebula Graph**. We also prepared living Coding Time for you, which will help you enter the wonderful world of graph database hand buy hand. 👏👏

![image](https://user-images.githubusercontent.com/56643819/71512130-dbd91600-28cf-11ea-9979-027553bc86a2.png)

### Product Updates

Weekly Pickup will select major product updates from [GitHub](https://github.com/vesoft-inc/nebula) issues and pr for you. Welcome to follow follow us on [GitHub](https://github.com/vesoft-inc/nebula) so that you'll be the first to know our latest updates.

- Optimization of the pushing down filters. Label: `optimization`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/947)
- Supporting for obtaining the metrics of the graphd. Label: `Graph`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/1451)
- Supporting Clang compiler for Ubuntu. Label: `compiling`. Details please refer to the [PR link](https://github.com/vesoft-inc/nebula/pull/1484)

### User Question

Weekly Pickup will select 3-5 user questions from technical communities both abroad and home. Yours suggestions are really appreciated.

- Are the two the same?

![image](https://user-images.githubusercontent.com/56643819/71512246-3f634380-28d0-11ea-8c21-219f536517ea.png)

**Answer from Nebula**:

Tag is the type of the vertices (represented by int32, you can regard it as an enumerated value), VID is the unique ID of a vertex (represented by int64). Consider the following example, _player_ is the vertex tag, 100 is the vertex's unique ID.

![image](https://user-images.githubusercontent.com/56643819/71512248-42f6ca80-28d0-11ea-8161-4cb1bd914495.png)

- Does **Nebula Graph's** storage engine add any capabilities based on RocksDB?

**Answer from Nebula**:

We adopt distributed KV (data consistency based on RAFT), sharding and graph semantics.

**Follow-up:** Does this mean the external interfaces are not KV any more?

**Answer from Nebula**:

It is mainly about the graph semantics, fetching vertices, edges, and properties; of course, KV is also supported.

- Can I query data based on certain properties and tags?

**Answer from Nebula**:

Not supported for the time being until the index function is developed. :)

### Recommended Reading

### Nebula Theatre

**Why does a graph database is named as Nebula？**

Nebula meas a cloud of gas and dust in outer space, which is gigantic just as big data. Nebula also means the beauty in the Marvel Comics. BTW, nebula is pronounced as [ˈnɛbjələ].

Nebula of the week: The Great Carina

![image](https://user-images.githubusercontent.com/56643819/71512267-586bf480-28d0-11ea-9563-0954310d63bf.png)

As jewel of the southern sky, the Great Carina Nebula, also known as NGC 3372, spans over 300 light-years, one of our galaxy's largest star forming regions. Like the smaller, more northerly Great Orion Nebula, the Carina Nebula is easily visible to the unaided eye, though at a distance of 7,500 light-years it is some 5 times farther away.

References:

- Robert Nemiroff (MTU) & Jerry Bonnell (UMCP), Phillip Newman (NASA);
- Astronomy Picture of the Day | 2018 December 27

![关注公众号](https://user-images.githubusercontent.com/56643819/69411505-0de2df80-0d48-11ea-88c0-444d157926f1.png)
