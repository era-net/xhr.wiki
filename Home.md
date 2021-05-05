# xhr

## Getting started
Download the xhr repository and add it as a script to your html document before your custom javascript file.  
`<script src="./xhr.min.js" type="text/javascript"></script>`    

add your own custom javascript file  
`<script src="./main.js" type="text/javascript"></script>`

You are now ready, to make an xhr instance like so:
```
    let x = new xhr();
    x.info();
```  
Now if you can see the xhr output in the console, you are done! Otherwise check if you inherited the repository correctly into your html document.

## Documentation
List of contents:
* [run()](#run)
* [get()](#get)
* [post()](#post)
* [sendFiles()](#sendFiles)
* [abort()](#abort)
* [info()](#info)

***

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

```
    sendFiles({
        url: str(url),
        data: obj({FormData}),
        progress: function({e, loaded, total, percent}),
        callback: function(rsp)
    })
```  
* url - link to server side
* data - javascript [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData/Using_FormData_Objects) object
* progress - serves the remaining filesize **if the response is computable**
* callback - response, callback function wich defines what should happen, once the request is fully loaded  
This method is used, to send files uploaded by a user to the server  

### abort()
`abort()`
* this function does not take any parameters  
This method is used, to immediately abort the request.  

### info()
`info()`  
This method can be called, to show the xhr info in the console.
