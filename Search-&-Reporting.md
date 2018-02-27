#### Most viewed web url
* `index=main sourcetype="access_combined" | stats count by uri_path | sort - count`
`index=main sourcetype="access_combined" | top uri_path`

#### Most used web browser
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | table browser, useragent`
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | top  browser`

#### Identifying Top referring website
* `index=main sourcetype="access_combined"| stats dc(clientip) AS Referals by referer_domain | sort - Referals | table Referals referer_domain`

#### Charting web-page response codes
* index=main sourcetype="access_combined"| chart count(eval(like(status,"2%"))) AS Success, count(eval(like(status,"4%") OR like(status,"5%"))) AS Error by uri_path
* index=main sourcetype="access_combined"|                                                                            eval info=case(like(status,"2%"),"Success", status!=200,"Error") | stats count by uri_path,info
* index=main sourcetype="access_combined" | eval link_quality=case( ((rsp_time < 15) OR (status == 200)),"Good" , rsp_time > 15,"Bad")  |table rsp_time, uri_path, link_quality, status

#### Web Resp time stats
* index=main sourcetype="access_combined" | eval link_quality=case( ((rsp_time < 15) OR (status == 200)),"Good" , rsp_time > 15,"Bad")  |table rsp_time, uri_path, link_quality, status