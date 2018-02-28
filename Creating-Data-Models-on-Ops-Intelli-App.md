#### Eval Expression
* `case(like(status,"1%"),"Informational",  like(status,"2%"),"Success", like(status,"3%"), "Redirect", like(status,"4%"), "Client Error", like(status,"5%"), "Server Error")`