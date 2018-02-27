#### Most viewed web url
* `index=main sourcetype="access_combined" | stats count by uri_path | sort - count`
`index=main sourcetype="access_combined" | top uri_path`

#### Most used web browser
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | table browser, useragent`
* `index=main sourcetype="access_combined" | eval browser=useragent | replace *Firefox* with firefox, *Chrome* with chrome, *MSIE* with "Internet Explorer", *Version*Safari* with Safari, *Opera* with Opera in browser | top  browser`

#### Identifying Top referring website
* `index=main sourcetype="access_combined"| stats dc(clientip) AS Referals by referer_domain | sort - Referals | table Referals referer_domain`
