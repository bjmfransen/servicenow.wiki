# Introduction

The AjaxBus eliminates the need to set up an Ajax call to exchange data between the client and the server. It allows for setting up a client side version of server side script include calls, using a very similar syntax. The only difference is that the asynchronous nature of the Ajax call forces the result to be processed using a promise, rather than directly as can be done on the server. While the library can be called directly, wrapping it in a more user friendly client side library will encourage the use of it. We will demonstrate this in the example-section by using the __RecordUtils libraries. As we look at the functionality, we will encounter various limitations on the code that uses AjaxBus. These are not serious limitations, but without keeping them in mind, the AjaxBus library will not work.

# Design

To keep the generic library simple and robust, some design choices were made that place some limitations on how to use it. These are:
- arguments and return values can only be a single, stringifiable object
- script include must be in the global scope
- script include/method name must be white listed in a property

## 1: methods arguments and return values must be a single, stringifiable object

Functions can take multiple arguments, but passing those arguments from the client to the server is not without its difficulties. To bypass those, we have chosen to pass only single objects to and from the server. This argument is called options, and contains all parameters as key-value pairs. This object van be stringified and sent to the server, where it is parsed and passed on to the method to be called.
The method itself also returns an options-object, which follows the reverse route: it is sent to the client in stringified form. On the client it is parsed, and passed on as argument to the resolve function.
This ensures that both client and server have access to the exact same data.

This limitation holds for arguments for all methods, including the initialize-method. The single value needs to be stringifiable data, i.e. it needs to be acceptable to the JSON.stringify method. This will include:

* string
* number
* boolean
* array of stringifiable items
* object with stringifiable values

This limitation also holds for the method's return value.

As an example, look at the server side version of getRecordList, with a more traditional call, accepting multiple, sequential arguments:

```
new __RecordUtils().getRecordList('sys_user', 'active=true', ['first_name', 'last_name', 'email'], max);
```

To accomodate the AjaxBus, a new version of this method was created:


```
new __RecordUtils().getRecordListOptions({
	table: 'sys_user', 
	query: 'active=true', 
	fieldList: ['first_name', 'last_name', 'email'], 
	max: max
});
```

Here, all parameters are named, and placed in the options-object.


## Limitation 2: global scope

The script include called needs to be in the global scope, for the AjaxBus to work. Provisions for other scopes can be made, but are not part of the current version of the library.

## Limitation 3: security property

If the above conditions are met, any library can be called from the client. This may constitute a security risk. To mitigate this, a property is introduced, where server calls need to be white-listed. Script include/method names are listed (comma separated), and checked server side. This way, the client side has no control over which methods can be called.

# Code 

## Client side

The first limitation allows us to keep both client and server libraries strikingly simple.
The client side code looks like this:

```
function AjaxBus(scriptIncludeName, methodName, options, constructorOptions) {
	return new Promise(function (resolve, reject) {
		var AjaxBus = new GlideAjax('__AjaxBus');
		AjaxBus.addParam('sysparm_name', 'run');
		AjaxBus.addParam('script_include_name', scriptIncludeName);
		AjaxBus.addParam('method_name', methodName);
		AjaxBus.addParam('options', JSON.stringify(options));
		AjaxBus.addParam('constructor_options', JSON.stringify(constructorOptions));

		AjaxBus.getXMLAnswer(function(strResponse) {
			var response = JSON.parse(strResponse);
			if (!response.state){
				response.state = {
					hasError: true,
					message: 'Uncaught error - no response state available'
				}
			}
			if (response.state.hasError) {
				reject(response.data);
			} else {
				resolve(response.data);
			}
		});
	});
}
```

To expose this ui script to client side scripts, it needs to be added to portal theme's JS includes.
The function itself takes four arguments:
- scriptIncludeName - the name of the global script include to be used
- methodName - name of the method in that script include to be called
- options - single argument of the method
- constructorOptions - single argument of the constructor (initialize)

The last two are single parameters. If a method should take more than one parameter, they can be combined into a single object.

The functionality itself is wrapped in a promise, which will be returned. This encapsulates the asynchronous functionality provided by the GlideAjax-call. This call is made to the server side part of the library. The arguments mentioned above are passed to it, the final two in stringified form.
When the call responds, the callback function is run with the response as its argument. We take the response and convert it back to an object. If something went wrong on the server, the hasError property will be true, and the promise will return the reject function. If the Ajax call succeeded, the resolve-function will be called. Both methods take the response data as their argument.

## Server side

The server side code looks like this:

```var __AjaxBus = Class.create();
__AjaxBus.prototype = Object.extendsObject(AbstractAjaxProcessor, {
    run: function(){
		var scriptIncludeName = ''+this.getParameter('script_include_name');
		var methodName = ''+this.getParameter('method_name');
		var options = JSON.parse(''+this.getParameter('options'));
		var constructorOptions = JSON.parse(''+this.getParameter('constructor_options'));
		var response = {
			state: {
				hasError: false
			},
			data: {}
		};

		// move this to a property
		var whiteList = gs.getProperty('allowed.client.server.calls', '__RecordUtils.getRecordList,__RecordUtils.getRecord');
		var isAllowed = whiteList.split(',').indexOf(scriptIncludeName+'.'+methodName) > -1;

		if (isAllowed){
			var si = new global[scriptIncludeName](constructorOptions);
			response.data = si[methodName](options);
		} else {
			response.state.hasError = true;
			response.state.message = scriptIncludeName+'.'+methodName+' is not whitelisted.';
		}

		return JSON.stringify(response);
	}
});
```

The parameters sent from the client are received and converted to strings (script include/method name) or parsed (options). After checking if the function was whitelisted, it is called in the global scope. Its response its then stringified and returned to the client

# Example

## __ReordUtils.getRecordList

The RecordUtils script include offers a set of methods retrieving and sending data to/from the database. We will use the getRecordList-method, which retrieves records from a table using a specified query. A list of fields is provided, limiting which fields values will be retrieved.
Here is an example of how it might be called on the server:

```javascript
var recordList = new _RecordUtils().getRecordList({
    table: 'sys_user',
    query: 'active=true',
    fields: ['first_name', 'last_name', 'email'],
    max: 5
})
gs.info(recordList[2].manager.display);
```

Note that the arguments are combined in a single objects. The reason for this is limitation 1. The client side uses a nearly identical syntax:

```javascript
new _RecordUtils().getRecordList({
    table: 'sys_user',
    query: 'active=true',
    fields: ['first_name', 'last_name', 'manager'],
    max: 5
}).then(function(recordList){
    // show the name of the manager of the third record in the data set
    console.log(recordList[2].manager.display
})
```

The only difference is that rather than returning the data itself, the client version of getRecordList returns a promise. The promises resolve function accepts the returned data as its argument.
A less contrived example would be showing a user's email address in a catalog client script that runs onChange of a user-reference:

```javascript
new _RecordUtils().getRecord({
    table: 'sys_user',
    sys_id: newValue,
    fields: ['email']
}).then(function(record){
    g_form.setValue('email', record.email.value, record.email.display);
})

```







