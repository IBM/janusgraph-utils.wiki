# Short Name

Develop a scalable graph database app using JanusGraph

# Short Description

Illustrate how to develop a twitter-like application using JanusGraph, covering model creation, data generation, data ingestion, and graph querying. 

# Offering Type

Data

# Introduction

This journey contains sample code and data for running a twitter-like application in JanusGraph. Developers can use or modify the utility code to build and operate their custom graph applications.

# Author

By Chin Huang, Yi-Hong Wang, Ted Chang, Simeon Monov

# Code

https://github.com/IBM/janusgraph-utils

# Demo

link to demo video

# Video

link to youtube video

# Overview

This journey contains sample data and code for running a twitter-like application in JanusGraph. The utility code illustrates how to use OLTP APIs to define schema, ingest data, and query graph. Developers can use or modify the code to build and operate their custom graph applications, or create similar java and groovy files to interact with JanusGraph.

When the reader has completed this journey, they will understand how to:

* Generate a synthetic graph dataset
* Load a graph schema from json
* Import graph data in csv files into JanusGraph database
* Query and update graph data using Console and REST API
* Setup and configure a scalable JanusGraph system

# Flow

https://github.com/IBM/janusgraph-utils/blob/master/doc/source/images/architecture.png

Prerequisites:
Install and configure JanusGraph, Cassandra, ElasticSearch, janusgraph-utils

1. The user generates Twitter sample schema and data using JanusGraph utilities
Run the command to generate data into /tmp folder
* ./run.sh gencsv csv-conf/twitter-like-w-date.json /tmp
Modify generated files under /tmp
Change schema.json to ensure unique edges
* "edgeLabels“, “Follows“, "multiplicity“: from "MULTI“ to “SIMPLE“
* "edgeLabels“, “Likes“, "multiplicity“: from "MULTI“ to “SIMPLE"
* "edgeLabels“, “Tweets“, "multiplicity“: from "MULTI“ to “ONE2MANY"
Change User.csv so the super user name matches the one in sample queries
* Change line 2 (node_id = 1), User to “Indiana Jones”, run sed -i '2s/.*/1,Indiana Jones/' /tmp/User.csv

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

https://janusgraph.wordpress.com/2017/08/30/develop-a-scalable-graph-database-app-using-janusgraph/

# Links

* [title](link): description