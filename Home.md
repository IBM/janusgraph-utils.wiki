# Short Name

Develop a graph database app using JanusGraph

# Short Description
This developer journey contains utility code and sample data for running a Twitter-like application in JanusGraph. Following a few simple steps, you will be able to see the essential parts of a graph application, such as schema, data, and use of APIs to ingest and query graph data. The schema loader and data importer code can be customized for your use cases. Additionally the data generator provides a convenient way to create test data in different sizes and shapes. So you can easily simulate real data and verify system performance to shorten development time.

# Offering Type

Data

# Introduction

Developers heard about graph databases and JanusGraph but often don't know what it takes to develop a graph database application, how to move data from a relational database to a graph database, and what to expect of graph database performance. This journey is created to answer some of the questions and provide tools to help address others. 

First a developer follows a few steps to understand how a Twitter application is developed in JanusGraph. Then the developer can check the schema loader and data importer code to learn the practical use of Java management APIs, and eventually expand or modify the code for custom schema and data operations. For example, one could export custom graph data from a SQL database into CSV files and use the data importer to load data from CSV files into JanusGraph. How about the graph database performance? The developer can take the graph data generator to create test data, simulating the real data in various sizes, and quickly verify system performance behaviors. Lastly, after learning how Gremlin queries and REST APIs work together to perform OLTP tasks, the developer could develop interesting front-end applications with API level integration to showcase specific graph data scenarios.


# Author

By [Chin Huang](https://developer.ibm.com/code/advocates/chin-huang/), [Yi-Hong Wang](https://developer.ibm.com/code/advocates/yi-hong-wang), [Ted Chang](https://www.linkedin.com/in/tedhtchang), [Simeon Monov](https://www.linkedin.com/in/simeon-monov-bb044b/)

# Code

* https://github.com/IBM/janusgraph-utils

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=1TQcPWgPvF8

# Overview

This journey contains sample data and code for running a twitter-like application in JanusGraph. The utility code illustrates how to use OLTP APIs to define schema, ingest data, and query graph. Developers can use or modify the code to build and operate their custom graph applications, or create similar java and groovy files to interact with JanusGraph.

When the reader has completed this journey, they will understand how to:

* Generate a synthetic graph dataset
* Load a graph schema from json
* Import graph data in csv files into JanusGraph database
* Query and update graph data using Console and REST API
* Setup and configure a distributed JanusGraph system

# Flow
![](https://github.com/IBM/janusgraph-utils/blob/master/doc/source/images/architecture.png)

Prerequisites:
Install and configure JanusGraph, Cassandra, ElasticSearch, janusgraph-utils

1. The user generates Twitter sample schema and data using JanusGraph utilities
2. The user loads schema and imports data in backend servers using JanusGraph utilities
3. The user makes search and update requests in a REST/custom client
4. The client app sends the REST requests to JanusGraph server
5. The JanusGraph server interacts with backend to process and return graph data

# Included components

* [Apache Cassandra](http://cassandra.apache.org/): An open source, scalable, high availability database.
* [JanusGraph](http://janusgraph.org/): A highly scalable graph database optimized for storing and querying large graphs.

# Featured technologies

* [Databases](https://en.wikipedia.org/wiki/IBM_Information_Management_System#.22Full_Function.22_databases): Repository for storing and managing collections of data.
* [Java](https://java.com/en/): A secure, object-oriented programming language for creating applications.

# Blog

* Title: Develop a scalable graph database app using JanusGraph
* Author: Chin Huang

Graph databases are particularly useful and powerful when working with complex hierarchical data structures. The application data is modelled and stored as nodes, edges, and properties to represent entities, relationships, and their attributes. A graph query language, instead of traditional SQL, is used to retrieve and manipulate data by traversing the graph over potentially a number of edges and nodes.

This journey provides a sample Twitter app and utility code to help you become familiar with developing a graph database application in JanusGraph, an open source scalable graph database solution.

The sample Twitter app consists of two parts:

1. The data model defines users and messages as nodes, and user actions as edges. A few indexes are included to utilize both the storage and the index backends for better query performance. You will be able to take the model to generate and import schema and data in JanusGraph in a few minutes. The sample schema can be found in the journey.

2. The sample queries are prepared for you to make basic search requests such as “find the tweets by your best friend in Jan 2017”, “find his/her tweets that his/her followers retweeted”, and write requests such as “create a user” and “create a tweet”. The easiest way to try queries out is in the Gremlin Console or using REST calls.

The utility code supports three key features:

1. Load schema: The schema importer reads GraphSON schema document and writes to JanusGraph. You can either run groovy script in the Gremlin Console or use sh with loadsch option to load the schema using JanusGraph Java API.

2. Generate data: The data generator takes a data model and generates a schema file, a few CSV files for graph data, and a data mapper file that defines the relationships between the graph schema and the contents in the CSV

3. Import data from CSV files: The CSV data importer imports graph data into JanusGraph using a schema file, a mapper file, and typically a few CSV data. While the data generator can generate these files, you can also create them from scratch for your particular datasets. Another cool feature is that the importer uses multiple workers to achieve full speed of data import. It is a good example of client apps using JanusGraph Java APIs to directly interact with the graph.

We also provide architecture diagram and instructions to show how to deploy and configure a distributed JanusGraph environment. The sample however can run with all components on a single server or virtual machine so you can quickly see the graph system in action.

Building a graph database application is fun. Be sure to get started with our journey, run the Twitter sample, and check out the utility code. You should be able to develop your own applications soon!

Please give us your feedback, and consider code contributions to help make JanusGraph and the utility even better in the future.

also available at: https://janusgraph.wordpress.com/2017/08/30/develop-a-scalable-graph-database-app-using-janusgraph/

# Links

* [JanusGraph](http://docs.janusgraph.org/0.1.0-SNAPSHOT/): JanusGraph is a highly scalable graph database optimized for storing and querying large graphs with billions of vertices and edges distributed across a multi-machine cluster.