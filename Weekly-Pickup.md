Weekly Pickup will select major product updates from [GitHub](https://github.com/vesoft-inc/nebula) issues and pr for you. Welcome to follow us on [GitHub](https://github.com/vesoft-inc/nebula) so that you'll be the first to know our latest updates.

## Pick of the 34th week in 2020

### Events of the Week

- [Release of Studio v1.1.0-beta](https://github.com/vesoft-inc/nebula-web-docker)

Studio v1.1.0-beta was uncovered with a major feature: supporting the `LOOKUP` syntax. Besides, it is also armed with these updates:

- On Explore:
  - Supports vertex query by Index
  - Supports pre-processing data to generate a VID for a vertex query
- On Console
  - Supports importing results of vertex query into Explore for visualized graph exploration
- Bug fixes
  - Fixed the bug that the console cannot correctly display the result for a vertex query for a boolean property

You are more than welcome to give Studio a shot and raise issues. Here is where you can get it: [https://github.com/vesoft-inc/nebula-web-docker](https://github.com/vesoft-inc/nebula-web-docker)

### Nebula Graph Updates

The updates of the Nebula Graph in the last week:

- When a query is partially successful, a warning message will appear to keep users informed of the failure. For more information, check this pull request: [https://github.com/vesoft-inc/nebula/pull/2290](https://github.com/vesoft-inc/nebula/pull/2290)
- Some configuration options are added for dynamically configuring RocksDB. For more information, check this pull request: [https://github.com/vesoft-inc/nebula/pull/2291](https://github.com/vesoft-inc/nebula/pull/2291), which is contributed by [@chenxu14](https://github.com/chenxu14)
- Fixed the bug that multiple services cannot be started on the same node in some cases. For more information, check this pull request: [https://github.com/vesoft-inc/nebula/pull/2289](https://github.com/vesoft-inc/nebula/pull/2289)
- The snapshot design is enhanced. Snapshots are created only when necessary and the performance is improved. For more information, check this pull request: [https://github.com/vesoft-inc/nebula/pull/2287](https://github.com/vesoft-inc/nebula/pull/2287)

## Pick of the 33rd week in 2020

The updates of the Nebula Graph in the last week: 

* Optimizes the GO syntax. The query performance of a GO statement is optimized by allocating memory in advance, avoiding string copy, and so on. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2268, which is contributed by @xuguruogu
* Fixed the bug that the logs cannot be output because of the second try of starting the meta, storage, or graph service. For more information, check these pull requests: 
https://github.com/vesoft-inc/nebula/pull/2289 and 
https://github.com/vesoft-inc/nebula/pull/2278
* Fixed the bug that the validity of the raft lease may be incorrect when replica_factor is set to 1. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2276
* Fixed the bug during compiling of JNI. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2271


## Pick of the 32nd week in 2020

Here are some updates in the last week: 

* Supports using the `FETCH RPOP ON` statement to retrieve the properties of multiple tags for more than one vertex. When this syntax is used together with another syntax in one statement, the pipe (`|`) can be used to pass the output of the previous syntax as the input of the `FETECH PROP ON` syntax. The `FETCH PROP ON *` statement supports retrieving the properties for multiple vertices. For more information, check the following pull requests: https://github.com/vesoft-inc/nebula/pull/2222 and https://github.com/vesoft-inc/nebula-docs/pull/117

* Supports exposing RocksDB statistics through Webservice. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2262

* Removed the lock for `FunctionManager`, improving the performance of frequent invocation by multiple threads. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2273

* Fixed the issue that Leader vote may fail during the `BALANCE LEADER` execution. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2232

* Restructured `VertexHolder::getDefaultProp`, improving the performance of retrieving the default value of a property. For more information, check this pull request: https://github.com/vesoft-inc/nebula/pull/2249

## Pick of the 31st week in 2020

* [GO syntax supports input of the int type for graph traversal](https://github.com/vesoft-inc/nebula/pull/2225)

Now you can use the GO syntax in Nebula Graph to retrieve data by passing a value of the int type. This update empowers you to traverse a graph in more scenarios and improves query performance by simplifying the query operation. 

### Applicable scenario

Vertex A has a property of the timestamp type for one TAG; and Vertex B uses Vertex A's timestamp property value as its VID for another TAG. With the new feature of the GO syntax, you can use the FETCH or the LOOKUP syntax to filter vertices and then pass the timestamp property values as the input of the GO statement to query the records at the specified time point. 

### Example

Now let's use an example to show the benefits of the new feature. 

We will create an example graph and explore it in Nebula Studio. The figure below shows how the exploration result looks like. 

<img src="https://user-images.githubusercontent.com/61895496/89595618-8f06e600-d887-11ea-996e-ea5340cfa665.png" alt="graph exploration" width="1311">

Follow these steps to create the example graph and to perform the query: 

1. Create a tag, t4, representing a user type. Its action_time property indicates the specified time point when a user performs an action. 
```nGQL
CREATE TAG t4(user_name string, action_time timestamp);
```

2. Create a tag, t5, representing an action type that users perform. 
```nGQL
CREATE TAG t5(user_action string);
```

3. Create an edge type representing the relationship between a user and action and the relationship is **play_games**.
```
CREATE EDGE play_games();
```

<img width="1311" alt="create two tags and one edge type" src="https://user-images.githubusercontent.com/61895496/89595917-78ad5a00-d888-11ea-8f9f-ca83959cd3a8.png">

4. Insert a vertex to represent a user. Its `VID` is set to `730`.
```nGQL
INSERT VERTEX t4(user_name, action_time) VALUES 730:("xiaowang", 1596103557);
```

5. Insert a vertex to represent an action, `play smart phone games`, and its `VID` is set to the `action_time` value of Vertex 730, representing that the user was playing smart phone games at the specified time point. 
```nGQL
INSERT VERTEX t5(user_action) VALUES 1596103557:("play smart phone games");
```

6. Insert an edge to represent the relationship of `play_games` between the user and the action. 
```nGQL
INSERT EDGE play_games() VALUES 730->1596103557:();
```

<img width="1311" alt="insert two vertices and one edge" src="https://user-images.githubusercontent.com/61895496/89595995-b316f700-d888-11ea-8c5e-e8077d3a3540.png">

With this new feature, only one statement as follows is needed for the query. This statement will do these tasks:

1. querying all properties of Vertex 730 for all TAGs
2. renaming the `t4.action_time` property as a variable, named `timeid`
3. passing the `timeid` variable to the `GO` statement to do the reversal query on the `play-games` edge
4. showing the `t5.user_action` property of the edge's source vertex with a new name, `player_action`
```nQGL 
FETCH PROP ON * 730 YIELD t4.action_time AS timeid | GO FROM $-.timeid OVER play_games REVERSELY YIELD $^.t5.user_action AS players_action;
```

<img width="1311" alt="fetch the action_time property of both vertices for the t4 tag" src="https://user-images.githubusercontent.com/61895496/89596070-e35e9580-d888-11ea-8e8c-76c7c1a62224.png">

## Pick of the 30th week in 2020

- [New features of the `FETCH` syntax](https://docs.nebula-graph.io/manual-EN/2.query-language/4.statement-syntax/2.data-query-and-manipulation