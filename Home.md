# xhr

## Getting started
Download the xhr repository and add it as a script to your html document before your custom javascript file.  
`<script src="./xhr.min.js" type="text/javascript"></script>`    

add your own custom javascript file  
`<script src="./main.js" type="text/javascript"></script>`

You can now use the xhr repository in your javascript document.

## Documentation
### `run()`  
`run(str(method), str(url))`
* method - either 'GET' or 'POST'
* url - link to server side  
This method is used, to run a server sided script without expecting any response from it.  

### `get()`
`get(str(method), str(url), callback(rsp)[onload], callback(p)[progress])`
* method - either 'GET' or 'POST'
* url - link to server side
* rsp - response, callback function wich defines what should happen, once the request is fully loaded
* p - progress callback - serves the remaining filesize **if the response is computable**  
This method is used, to get data from a server.  

### `post()`
`post(str(method), str(url), callback(rsp)[onload], obj(data))`
* method - either 'GET' or 'POST'
* url - link to server side
* rsp - response, callback function wich defines what should happen, once the request is fully loaded
* data - javascript object with the data to send  
This method is used, to send data to a server  

### sendFiles()

