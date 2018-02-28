#### Calculate average session time in a website
* `index=main sourcetype="access_combined" | transaction JSESSIONID | stats avg(duration) as Avg_Session_Time`