The API request must be POST request, other type of request such as GET or PUT will be ignored.

Sample REST URL : http://getonboard.xyz/api/42/LifeApp

## Mandatory Input Parameters
**first_name** = can only contain alphabet, number and !?,_.- (regex: /\A[a-zA-Z0-9 !?,_.-]+\z/) 

**last_name** = can only contain alphabet, number and !?,_.- (regex: /\A[a-zA-Z0-9 !?,_.-]+\z/)  

**email** = adhere to standard email regex (regex: /\A[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}\Z/i)  

## Optional Input Parameters

**redirect_url** = must be a valid url scheme, else it won't be redirected

## Return value
**result** = result of the request ('true' for successful request, 'false' for failed request)  

**message** = description of why the request failed, this value is only returned when the request fail  

**content** = data that will be appended to the csv file, this value is only returned when the request success  

**requester** = HTTP referrer of the request, this value is only returned when the request success  

**file_size** = Current file size of the csv file in dropbox, this value is only returned when the request success  

