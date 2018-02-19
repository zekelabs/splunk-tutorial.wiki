### Introduction to Splunk Enterprise

***

![](https://github.com/zekelabs/splunk-tutorial/blob/master/splunk-whatis.png)

* Splunk Enterprise is a software product that enables you to search, analyze, and visualize the machine-generated data gathered from the websites, applications, sensors, devices, and so on, that comprise your IT infrastructure or business.

* After you define the data source, Splunk Enterprise indexes the data stream and parses it into a series of individual events that you can view and search.

* You can use the search processing language or the interactive pivot feature to create reports and visualizations.

### Features
* **Indexing**	Splunk Enterprise indexes machine data. This includes data streaming from packaged and custom applications, application servers, web servers, databases, networks, virtual machines, telecoms equipment, operating systems, sensors, and so on, that make up your IT infrastructure. The maximum indexing volume depends on the Splunk Enterprise license.
Search	Search is the primary way users navigate data in Splunk Enterprise. You can write a search to retrieve events from an index, use statistical commands to calculate metrics and generate reports, search for specific conditions within a rolling time window, identify patterns in your data, predict future trends, and so on. Searches can be saved as reports and used to power dashboard panels.

* **Alerts**	Alerts are triggered when conditions are met by search results for both historical and real-time searches. Alerts can be configured to trigger actions such as sending alert information to designated email addresses, post alert information to an RSS feed, and run a custom script, such as one that posts an alert event to syslog.
Reports	Reports are saved searches and pivots. You can run reports on an ad hoc basis, schedule them to run on a regular interval, and set a scheduled report to generate alerts when the result of a run meet particular conditions. You can add reports to dashboards as dashboard panels.

* **Dashboards**	Dashboards are made up of panels that contain modules such as search boxes, fields, charts, tables, forms, and so on. Dashboard panels are usually connected to saved searches or pivots. They can display the results of completed searches as well as data from real-time searches that run in the background.
Pivot	Pivot refers to the table, chart, or data visualization you create using the Pivot Editor. The Pivot Editor lets users map attributes defined by data model objects to a table or chart data visualization without having to write the searches to generate them. Pivots can be saved as reports and added to dashboards.

* **Data model**	Data models encode specialized domain knowledge about one or more sets of indexed data. They enable users of the Pivot Editor to create compelling reports and dashboards without designing the searches that generate them. Data models can have other uses, especially for Splunk app developers.