#### Most viewed web url
* `index=main sourcetype="access_combined" | stats count by uri_path | sort - count`
`index=main sourcetype="access_combined" | top uri_path`

#### Most used web browser
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | table browser, useragent`
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | top  browser`

#### Identifying Top referring website
* `index=main sourcetype="access_combined"| stats dc(clientip) AS Referals by referer_domain | sort - Referals | table Referals referer_domain`

#### Charting web-page response codes
* `index=main sourcetype="access_combined"| chart count(eval(like(status,"2%"))) AS Success, count(eval(like(status,"4%") OR like(status,"5%"))) AS Error by uri_path`
* `index=main sourcetype="access_combined"|                                                                            eval info=case(like(status,"2%"),"Success", status!=200,"Error") | stats count by uri_path,info`
* `index=main sourcetype="access_combined" | eval link_quality=case( ((rsp_time < 15) OR (status == 200)),"Good" , rsp_time > 15,"Bad")  |table rsp_time, uri_path, link_quality, status`

#### Web Resp time stats
* `index=main sourcetype="access_combined" | eval link_quality=case( ((rsp_time < 15) OR (status == 200)),"Good" , rsp_time > 15,"Bad")  |table rsp_time, uri_path, link_quality, status`

#### Top Viewed Products
* `index=_* OR index=* sourcetype=access_combined uri_path="/viewItem" OR uri_path="/addItem" status=200 | dedup JSESSIONID uri_path item | chart count(eval(uri_path="/viewItem")) as view, count(eval(uri_path="/addItem")) as add by item | sort - view | head 10`

#### Application Memory Usage
* `index=main sourcetype=log4j perfType="MEMORY" | eval mem_used_pc= round((mem_used/mem_total)*100,2) | eval mem_available_pc= 100-mem_used_pc | timechart span=15m avg(mem_used_pc) avg(mem_available_pc)`

#### IpLocation
* `index=main sourcetype="access_combined" | iplocation clientip | fillnull value="Unknown" City,Country,Region | replace "" with "Unknown" in City,Country,Region | stats count by JSESSIONID,clientip,City, Country, Region | fields clientip, City, Region, Country`

#### Showing vistors in map
* `index=main sourcetype="access_combined" clientip="$ip$"| iplocation clientip | fillnull value="Unknown" Country | search City="$city$" Region="$region$" Country="$country$" | stats count by Country | fields Country, count | geom geo_countries featureIdField=Country`