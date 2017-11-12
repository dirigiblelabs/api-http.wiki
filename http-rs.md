The http-rs module is designed to create and run a broad range of HTTP REST Services.

#### An very simple example (hello-api.js):
<pre>
var rs = require('http/rs');

// serve GET HTTP requests sent to resource path "" (i.e. directly to hello-api.js)
rs.service()
  .resource("")
    .get(function(ctx, request, response){
         response.println("Hello there!");
       })
  .execute();
</pre>

Sending `GET /services/js/v3/test/hello-api.js` to the server, hosting the piece of code above in `test/hello-api.js` will return response body `"Hello there!"`.  

# Overview

Consider the simple sample above. Let's have a closer look at the methods chained in this fluent API.  

First, we requested a new REST service instance from the framework:  

`rs.service()`  

Next, we configured the instance to serve HTTP GET requests sent to root path "" using the supplied function:  
<pre>
.resource("")
  .get(function(ctx, request, response){
       response.println("Hello there!");
  })
</pre>

Technically, configuration is not required to execute a service, but obviously it will do nothing if you don't instruct it what to do. 

Finally, we run the service:  

`.execute();`

Now, this is a fairly simplistic example aiming to give you a hint of how you can bring up a REST API to life with http-rs and there is a whole lot more that we shall explore in the next sections.

## Define REST APIs

First, let us emphasize that on almost every stage of design and run of a REST API you can choose between two options. You can either configure your service using the http-rs fluent API for mappings design, or you can supply a configuration object and have it done in one step. For example, the simple sample that we started with, is completely identical with this one, which uses a configuration object and provides it to the `service` function:  

<pre>
rs.service({
  "": {
    "get":[{
      "serve": function(ctx, request, response){
         response.println("Hello there!");
       }
    }]
  }
}).execute();
</pre>

It is also completely identical with this one: 

<pre>
rs.service()
  .resource("", {
    "get":[{
      "serve": function(ctx, request, response){
         response.println("Hello there!");
       }
    }]
  }).execute();
</pre>

or this one:

<pre>
rs.service()
  .resource("")
    .get([{
        "serve": function(ctx, request, response){
          response.println("Hello there!");
        }
     }]).execute();
</pre>

You probably noticed the `serve` member in the configuration object and that it's the same function that we passed as argument to the `get` method. Every configuration member has a fluent API method counterpart and where it's convenient there are 'shortcuts' in the fluency. For example, there actually is a `serve` method available in the fluent API and the fact that we passed the function directly to the `get` method is just making use of one of those shortcut conveniences. But we could equally be entirely explicit and write it like this:  

<pre>
rs.service()
  .resource("")
    .get()
      .serve(function(ctx, request, response){
         response.println("Hello there!");
       })
  .execute();
</pre>

So why bother introducing a dedicated `serve` method? Well, there are actually a number of other configurations that you might want to setup for your get method, such as the content media types that it consumes or produces, so out first variant was applicable only if there's not much more to setup.

Note that there is also this third configuration option that combines the fluent API and a configuration option. Using it essentially you will be exploiting the fluent API to configure your service but you will not start from scratch as you will supply a configuration option. Many of the API methods accept as a second argument configuration object and this doesn't prevent you to continue the API design with fluent API to enhance or override it. For example:

<pre>
rs.service({
  "": {
    "get":[{
      "serve": function(ctx, request, response){
         response.println("Hello there!");
       }
    }]
  }
})
.resource("")
    .post()
      .serve(function(ctx, request, response){
         console.info(request.readText());
       })
.execute();
</pre>

This is useful, when you have some basis protocol and you want to enhance or override it. 

### New API Definition

`rs.api(oConfiguration?)` 

We start defining a new API with: `var helloApi = rs.api()`. This returns a new instance that we can use to model our API.  
Alternatively, we could initialize the API with a configuration JavaScript object so we don't start from scratch. The example below is equivalent to the definition created with the API above.

Example:  
<pre>
rs.api({
  "": {
    "get": [{
      "serve": function(ctx, request, response){
        response.println("Hello there!");
      }
    }]
  }
})
</pre>
The model of the configuration object will be discussed below.

** Not adapted to the new API yet. May contain obsolete sections **
### API Resource Definition

`api.resource(sPath)`  

Next, we would like to define the resource that our API will expose" `helloApi.resource("");`.  
This creates a new resource definition instance with the given path, or returns an existing one, if any. The first parameter of the `resource` method is a string that defines the path of this resource. It can be changed using the `path(sPath)` method of the resource instance. 
You can explore a resource configuration by invoking the `configuration()` method on it.

### Resource Verb (Method) Handler Definition

`resource.get()`  
`resource.post()`  
`resource.put()`  
`resource["delete"]()` and `resource.remove()`    
`resource.method('methodName', oConfiguration?)` and `resource.verb('methodName', oConfiguration?)`    

Now, we need to define an HTTP Verb for a resource: `resource.get()`. This returns a new verb handler definition instance.

### Resource Verb (Method) Handler Constraints Definition 

`resource.get().consumes(arrMimeTypes)`
`resource.get().produces(arrMimeTypes)`

Optionally, but also quite likely, we will add some constraints on the data type consumed and produced by our resource verb handler: `resource.get().consumes(["*/json"]).produces(["application/json"])`  
At execution time, these will be matched for compatibility against the HTTP request to the resource before delegating to the handler processing function. You can use wildcards (*) in the MIME types arguments both for type and sub-type and it will be considered as *anything* during the execution.

### Resource Verb (Method) Handler Execution Functions Definition 

`resource.get().before(fCb)`  
`resource.get().serve(fCb)`    
`resource.get().catch(fCb)`  
`resource.get().finally(fCb)`  

A valid, executable verb handler requires at least the `serve` callback function to be execution:  
<pre>
resource.get().serve(function(ctx, request, response){
   response.println('OK');
});
</pre>
The rest are optional and/or have default implementations.  
The flow of execution of the callback is the following.  
Provided that a handler is matched for execution, the control flow will invoke the callbacks using the following schema (pseudocode): 
<pre>
try{
  before(ctx, request, response);
  serve(ctx, request, response);
} catch(err){
  catch(ctx, err, request, response);
} finally {
  finally();
}
</pre>

Errors throw from the `before` and `serve` callbacks are delegated to the `catch` callback. There is a default `catch` callback that sends formatted error back in the response and it can be overridden using the `catch` method. The finally callback is invoked after the response has been flushed and closed (regardless if in error or success) and can be used to cleanup resources.  
Example:  
<pre>
api.resource("")
  .get()
    .before(function(ctx, request, response){
       request.setHeader('X-arestme-version', '1.0');
    })
    .serve(function(ctx, request, response){
       response.println('Serving GET request');
    })
    .catch(function(ctx, err, request, response){
       console.error(err.message);
    })
    .finally(function(){
       console.info('GET request processing finished');
    })
</pre>

Experiment with throwing Errors in before and serve too with or without a catch callback defined.

### Defining readonly APIs

`api.readonly()`  

An obvious way of defining readonly APIs is to use only the `GET` verbs definitions. In some cases though APIs can be created from external configuration that also contains other verb handlers, or we can receive an API instance form another module factory or we want to support two instances of the same API with minimal code. In these cases, we already non-GET verbs that we have to get rid of somehow. Here the `readonly` method steps in and does exactly this - removes all but the GET resource handlers if any.  

Example:  
<pre>
api
  .resource("")
    .post()
      .serve(function(){});
    .get()
      .serve(function(){});
api.readonly().service().execute();
</pre>
If you inspect the configuration after `api.readonly()` is invoked (use `api.configuration()`) you will notice that the post verb definition is gone. Consecutively, POST requests to this resource will end up in Bad Request (400).

### Finding a Resource Verb Handler

`api.find(sPath, sVerb, arrConsumesTypes, arrProducesTypes)`

Suppose you want to redefine a handler definition to e.g. change the serve callback, add a before handler, change or add to the consumes media types constraint etc. To do that you need a reference to the handler, which is identified by the four parameters - *resource path*, *resource verb*, *consumes constraint array* (not necessarily in same order), *produces constraint array* (not necessarily in same order). On a successful search hit you get a reference to the handler definition and can perform changes on it. 

Example:
<pre>
api
  .resource("")
    .get()
      .serve(function(){});
</pre>

With this API definition, invoking `api.find("","get")` will return a reference to the only get handler defined there and you can manage it. Note that you get a reference to the configuration and not an API.  

Example:
<pre>
// add produces constraint and redefine the serve callback
var handler = api.find("", "get");
handler.produces = ["application/json"]
handler.serve = function(){
  console.info("I was redefined");
}
</pre>

With consumes and produces constraints on a resource verb handler, getting a reference will require them specified too.

Example:  
<pre>
api
  .resource("")
    .post()
      .consumes(['application/json', 'text/json']) 
      .produces(['application/json']) 
      .serve(function(){});
var handler = api.find("", "post", ['text/json', 'application/json'], ['application/json']);
</pre>

Note, that the order of the MIME type string values in the consumes/produces array parameters is not significant. They will be sorted before matching the sorted corresponding arrays in the definition.

### Disabling a Resource Verb Handler

`api.disable(sPath, sVerb, arrConsumesTypes, arrProducesTypes)`

Similar to the use cases explored for the `readonly` method above yo might not be in full control of the definition of the API, but rather *takeover* at some point. Similar to the `readonly` method, this one will remove the handler definition identified by the four parameters - *resource path*, *resource verb*, *consumes constraint array* (not necessarily in same order), *produces constraint array* (not necessarily in same order), but it will do it for any verb, not only 'GET'. In that sense `readonly` is a specialization of this one only for GET verbs.  

Example:
<pre>
rs.api({
  "": {
    "post": [{
      serve: function(){}
    }],
    "get": [{
      serve: function(){}
    }]
  }
}).disable("", "post");
</pre>

With this API definition, invoking `api.find("","get")` will return a reference to the only get handler defined there and you can manage it. Note that you get a reference to the configuration and not an API.  

Example:
<pre>
// add produces constraint and redefine the serve callback
var handler = api.find("", "get");
handler.produces = ["application/json"]
handler.serve = function(){
  console.info("I was redefined");
}
</pre>

## Construct executable REST service

`api.service()`

An API definition can be used to construct service instances. Each invocation of `api.service()` creates a new service instance, which is capable of matching HTTP requests to the API definition and invoke the callback handlers in the execution flow described above.


## Execute REST service

`service.execute(request?, response?)`

An REST API service instance obtained with `api.service()` can be executed with: `api.service().execute()`. With a valid request and response, this will invoke the request-to-API matching algorithm and upon success will trigger the execution flow or will send a Bad Request error to the client otherwise.

# API definition model
In progress. Check back later.
Schema:  
<pre>
{
  pathString: {
    verbString: [{
      "consumes": ["types/subtype|*/subtype|type/*|*/*"]
      "produces": ["types/subtype|*/subtype|type/*|*/*"]
      "before": Function
      "serve": Function
      "catch": Function
      "finally": Function
    }]
  }
}
</pre>

# API
In progress. Check back later.

## http-rs (module exported)
### api(oConfiguration?)
- param oConfiguration (optional)
- returns: RestAPI
Produces new API definition instance, optionally initialized with the oConfiguration parameter.
### service()
- returns HttpController

## RestAPI
### resource(sPath)
- param sPath
- returns Resource
### configuration()
### find(sPath, sverb, arrConsumes, arrProduces)
### disable(sPath, sverb, arrConsumes, arrProduces)
### readonly()

# Resource
### configuration()
- returns Object
### resource.get()
- returns ResourceVerbHandler
### resource.post()
- returns ResourceVerbHandler
### resource.put()
- returns ResourceVerbHandler
### resource.delete()
- returns ResourceVerbHandler
### resource.remove()
- returns ResourceVerbHandler
### resource.method(sMethodName, oConfiguration?)
- returns ResourceVerbHandler
### resource.verb(sMethodName', oConfiguration?)
- returns ResourceVerbHandler

## ResourceVerbHandler
### consumes(arrMimeTypeStrings)
- returns ResourceVerbHandler
### produces(arrMimeTypeStrings)
- returns ResourceVerbHandler
### before(fCallback)
- returns ResourceVerbHandler
### serve(fCallback)
- returns ResourceVerbHandler
### catch(fCallback)
- returns ResourceVerbHandler
### finally(fCallback)
- returns ResourceVerbHandler

## HttpController
### execute(request?, response?)