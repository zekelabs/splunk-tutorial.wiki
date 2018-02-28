#### Eval Expression
* `case(like(status,"1%"),"Informational",  like(status,"2%"),"Success", like(status,"3%"), "Redirect", like(status,"4%"), "Client Error", like(status,"5%"), "Server Error")`

#### Model Query
* `| datamodel Web_Access All_Web_Access search | rename All_Web_Access.* AS *`
* `| datamodel Web_Access All_Web_Access search | rename All_Web_Access.* AS * | search is_Error = 1 | stats count by status_category`

### RegEx
* `(?<Service>\w+)(?=\])`