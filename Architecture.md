### Introduction to Splunk Enterprise

***

![](https://github.com/zekelabs/splunk-tutorial/blob/master/splunk-whatis.png)

* Splunk Enterprise is a software product that enables you to search, analyze, and visualize the machine-generated data gathered from the websites, applications, sensors, devices, and so on, that comprise your IT infrastructure or business.

* After you define the data source, Splunk Enterprise indexes the data stream and parses it into a series of individual events that you can view and search.

* You can use the search processing language or the interactive pivot feature to create reports and visualizations.

### Features
* Indexing	
* Alerts	
* Dashboards
* Pivot
* Data model

### Components
* Apps
* Forwarder
* Indexer
* Search Head

### Splunk Users
![](https://github.com/zekelabs/splunk-tutorial/blob/master/splunk-usersd.png)

### Types of forwarders
* Universal Forwarder
* Heavy Forwarder
* Light Forwarder ( deprecated )

### Types of forwarder data
* Raw ( UF )
* Unparsed ( UF/HF )
* Parsed ( HF )

### Data Consolidation

![](http://docs.splunk.com/images/thumb/7/70/30_admin13_forwardreceive-dataforward_60.png/700px-30_admin13_forwardreceive-dataforward_60.png)

### Load Balancing

![](http://docs.splunk.com/images/thumb/3/35/30_admin13_forwardreceive-balance_60.png/700px-30_admin13_forwardreceive-balance_60.png)

### Routing & Filtering ( Only by heavy forwarder )

![](http://docs.splunk.com/images/thumb/b/be/30_admin13_forwardreceive-datarouting_60.png/700px-30_admin13_forwardreceive-datarouting_60.png)

### Forwarder & Indexer Cluster

![](http://docs.splunk.com/images/thumb/5/58/Simplified_basic_cluster_60.png/700px-Simplified_basic_cluster_60.png)

### Forward to non-Splunk System

![](http://docs.splunk.com/images/thumb/6/63/30_admin13_forwardreceive-thirdparty_60.png/700px-30_admin13_forwardreceive-thirdparty_60.png)

### Intermediate forwarding
This kind of setup is useful when, for example, you have many hosts in different geographical regions and you want to send data from those forwarders to a central host in that region before forwarding the data to an indexer. All forwarder types can act as an intermediate forwarder.

### Splunk Enterprise licensing
* Splunk Enterprise licenses specify how much data you can index per calendar day (from midnight to midnight by the clock on the license master).
* Either licences are installed locally
* A splunk Enterprise instances as a license master and set up a license pool from which other indexers, configured as license slaves, can draw.
* Connection between licensing server & slaves are important, otherwise features will be limited

### Splunk Enterprise licenses
* No-enforcement license
* Enterprise trial license
* Sales trial license
* Dev/Test licenses

#### Free licence 
* Multiple user accounts and role-based access controls
* Distributed search
* Forwarding in TCP/HTTP formats (you can forward data to other Splunk software instances, but not to non-Splunk software instances)
* Deployment management (including for clients)
* Alerting/monitoring
* Authentication and user management, including native authentication, LDAP, and scripted authentication.

### Scaling Splunk
#### Key Functions 
* It ingests data from files, the network, or other sources. - Data Input - Forwarders
* It parses and indexes the data. Responses to search request from Search Head. - Indexing - Indexers
* It runs searches on the indexed data. - Search - Search Heads

 ![](http://docs.splunk.com/images/thumb/b/b9/Small_enterprise_deployment.png/700px-Small_enterprise_deployment.png)

### Index Clusters & Search Head Clusters
* Horizontal scaling
* High Availability
* No single point of failure

### Splunk Data Pipeline
* Input - Breaks into 64K blocks - add metadata to each block ( host, source, source type ) 
* Parsing - Breaks data into individual streams
* Indexing
* Search

![](http://docs.splunk.com/images/5/5e/Datapipeline1_60.png)