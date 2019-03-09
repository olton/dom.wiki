# Ajax in M4Q

`M4Q` contains a method for using `ajax` requests via `XMLHttpRequest`. Method return a `Promise`.
With this method, you can send a request to the server and get a response from it. You can send to the server next data types: `form`, `input[type=file]`, `json` and `string`.

`M4Q` also contains short aliases for `$.ajax`: `$.post`, `$.get`, `$.put`, `$.patch`, `$.delete` and `$.json`.

### Method signature
```
$.ajax({options})
```
### Return value
Method `$.ajax` return a `Promise`. You can use `then` method of the `Promise` or events options for obtaining result.
```
$.ajax({...}).then(resolve, reject)
```
```
$.ajax({
    method: "GET",
    url: "http://website.com"
}).then(
    function(response){...}, // success
    function(xhr){...} // error
)
```
```
$.ajax({
    method: "GET",
    url: "http://website.com",
    onload: function(e, xhr){
        console.log(xhr.response);
    }
})
```

### Options
You must define options for `$.ajax` method:
#### Request option
- **url** (required or can be defined as `action` in the `form`)
- **method** (default `GET`)
- **async** (default `true`)
- **data** (default `null`)
- **timeout** (default `null`)
- **withCredentials** (default `false`)
- **headers**
- **returnValue** (must be `xhr` or `response` (default))
#### Events options
- **onload**
- **onstate**
- **onerror**
- **ontimeout**
- **onprogress**
- **onloadstart**
- **onloadend**
- **onabort**

### Aliases
All aliases methods have the next signature:
```
$.[post|get|put|patch|delete|json](url, data, options)
```

### Examples
#### Simple get with ajax
```
$.ajax({
    url: "http://website.com",
    method: "GET",
    data: {
        id: user_id,
        name: user_name
    }
}).then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Simple get
```
$.get("http://website.com").then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Get JSON
```
$.json("http://website.com").then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Post data
```
$.post("http://website.com", {
  id: user_id,
  name: user_name
}).then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Post form
```
<form action="http://website.com" method="post" id="form1">
    <input type="text" name="user_name">
</form>
```
```
$.post(null, document.getElementById("form1")).then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Post input[type=file] element without a form
```
<input type="file" name="user_files" id="user_files">
```
```
$.post("http://website.com", document.getElementById("user_files")).then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Post array
```
var myArray = ["Ben", "Abbot", "23"]
$.post("http://website.com", JSON.stringify(myArray)).then(
    function(response){
        console.log(response);
    },
    funcrion(xhr){
        console.log(xhr.status, xhr.statusText);
    }
)
```
#### Using events in options
```
var max_size_in_bytes = 104267776;
$.get(
    "long_archive_file.zip",
    null, {
        onprogress: function(e, x){
            console.log(e.loaded + " bytes transferred\n");
            if (e.loaded > max_size_in_bytes) {
                    x.abort();
                    console.log("Aborted");
            }
        },
        onstate: function(e, x){
            console.log(x.readyState);
        },
        onabort: function(e, x){
            console.log("Request aborted");
        }
    }
).then(function(response){
    console.log("Long response executed");
}, function(xhr){
    console.log("Error", xhr);
});
```


