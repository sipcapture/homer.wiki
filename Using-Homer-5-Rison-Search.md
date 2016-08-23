# __HOMER 5__ 

![splitter](http://i.imgur.com/lytn4zn.png)

## RISON Search Parameters

Homer 5 Search **#result** page accepts and supports optional "rison" URL parameters

### Example URL + Rison
<pre>
#result?query=(trancall:'true',startts:'1450529267',endts:'1450538873',search_ruri_user:'1234')
</pre>

### Available fields:

* Transaction Type
<pre>
trancall
tranreg
tranrest
</pre>

* Time Range
<pre>
startts / endts (timestamp)
startdate /enddate (date object)
</pre>

* Session Parameters
<pre>
limit
</pre>

* Search Parameters
<pre>
search_callid
search_ruri_user
search_from_user
search_to_user
search_pid_user
</pre>

  * AND / OR logic
  <pre>
  search_orand
  </pre>
