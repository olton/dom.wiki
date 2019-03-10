# M4Q Constructor

Constructor in `m4q` can **create**, **select**, **import** elements and **generate** `document.ready` function.  

- `$( "<div>" )` - create by `tag name`
- `$( "<div>", context )` - create in context
- `$( "<div>", {...} )` - create by tag with attributes as object
- `$( "<div>any_text_or_html</div>" )` - create by `html`
- `$( "div" )` - select by `tag name`
- `$( ".div" )` - select by `class name`
- `$( "#div" )` - select by `id`
- `$( $(...) )` - create by `m4q` as argument
- `$( jQuery(...) )` - import from jQuery
- `$( function(){} )` - Create document.ready function

## Creating elements
Created elements returns as `m4q` object. To get `HTMLElement` you must request element from `m4q` object by index.

#### Create element by tag name
You can create an element by `tag name`. 
The created element will **not append** into `DOM`. 
You must insert element into `DOM` with one of `m4q` manipulation function or on of special `DOM` functions. 
Created element returns as `m4q` object. 
```
var div = $("<div>");
div.appendTo($("body"));
``` 
```
var div = $("<div>")[0];
document.body.appendChild(div);
```

#### Create element in context
You can create element and append it to context with using second constructor parameter.
```
var context = $("body");
var div = $("<div>", context);
console.log(div.parent()[0].tagName);
```  

#### Create element with attributes
You can create element with required attributes. To add attributes to created element, define these in second constructor parameter.
The created element will **not append** into `DOM`. 
You must insert element into `DOM` with one of `m4q` manipulation function or on of special `DOM` functions. 
```
var div = $("<div>", {
    id: "elementId"
    class: "my_class"
});
``` 

#### Create elements from HTML text
You can create element(s) from `html`. Parameter for constructor must be a valid html string. Also you can insert created element(s) into context.
```
var div = $("<div><p>Lorem ipsum</p></div>");
var div = $("<div><p>Lorem ipsum</p></div>", $("body"));
var div = $("<div><p>Lorem ipsum 1</p></div><div><p>Lorem ipsum 2</p></div>", $("body"));
```

