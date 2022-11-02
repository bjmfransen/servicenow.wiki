# Introduction

The AjaxBus eliminates the need to set up an Ajax call to exchange data between the client and the server. It allows for setting up a client side version of server side script include calls, using a very similar syntax. The only difference is that the asynchronous nature of the Ajax call forces the result to be processed using a promise, rather than directly as can be done on the server. We will demonstrate functionality by using the __RecordUtils libraries. As we look at the functionality, we will encounter various limitations on the code that uses AjaxBus. These are not serious limitations, but without keeping them in mind, the AjaxBus library will not work.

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



## Limitations

### Limitation 1: methods can only accept one argument

Earlier versions of getRecordList had a more traditional call, accepting multiple, sequential arguments:

```
new __RecordUtils.getRecordList('sys_user', 'active=true', ['first_name', 'last_name', 'email'], max);
```

In design, a decision was made to combine these into a single options-argument. Most important reason for that is that this allows us to stringify the arguments object and send it to the server, where it can be parsed back into its original form. This way, client and server have access to identical data. The call then looks like the call above.


This limitation holds for arguments for all methods, including the initialize-method. The single value needs to be stringifiable data, i.e. it needs to be acceptable to the JSON.stringify method. This will include:

* string
* number
* boolean
* array of stringifiable items
* object with stringifiable values

This limitation also holds for the method's return value.


### Limitation 2: global scope

The script include called needs to be in the global scope, for the AjaxBus to work. Provisions for other scopes can be made, but are not part of the current version of the library.

### Limitation 3: security property

If the above conditions are met, any library can be called from the client. This may constitute a security risk. To mitigate this risk, a property is introduced, where server calls need to be white-listed. Script include/method names are listed (comma separated), and checked server side. This way, the client side has no control over which methods can be called.





