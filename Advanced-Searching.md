#### Calculate average session time in a website
* `index=main sourcetype="access_combined" | transaction JSESSIONID | stats avg(duration) as Avg_Session_Time`

#### Calculating avg execution time for web req
* `index=main sourcetype="access_combined" | join JSESSIONID usetime=true earlier=false [ search index=main sourcetype=log4j | transaction threadId maxspan=5m | eval JSESSIONID=sessionId ]`

#### Analyzing relationship of web requests
* `index=main sourcetype="access_combined" NOT status=200 | associate uri status`