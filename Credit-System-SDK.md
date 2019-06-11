
# Overview
API accessible via the plugin SDK that allows plugin developers to add and manage user credits. Credits can be managed and consumed via the API’s for in-app purchases.

# Prerequisites

On the widget page or control page you need to include scripts/buildfire/services/creditSystem/creditSystem.js:

``` <script src="../../../scripts/buildfire/services/creditSystem/creditSystem.js"></script> ```

# Methods

### **`buildfire.services.creditSystem.addUser({},function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `options` : object
   * `access_token`: string, required
      * This property is required to authenticate a user.
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var options = {
  ‘access_token’: ‘’
};

var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.addUser(options, callback);

```

### **`buildfire.services.creditSystem.addCredit({},function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `options` : object
   * `access_token`: string, required
      * This property is required to authenticate a user.
   * `amount`: decimal, required
      * This property is the amount of credit you would like to add to a users account.
   * `provider`: string, required
      * This string indicates the provider that was used to process the transaction.
   * `stripe`: object, required
      * This property is the amount of credit you would like to add to a users account.
	 * `source_token`: string, required
      	 * This property is the token that the user authenticated to stripe with.
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var options = {
  ‘access_token’: ‘’,
  ‘amount’: 3.12,
  ‘provider’: ‘stripe’,
  ‘stripe’: {
    ‘source_token’: ‘’
  }
};

var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.addUser(options ,callback);

```

### **`buildfire.services.creditSystem.consumeCredit({},function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `options` : object
   * `credit_amount`: decimal, required
      * This property is the amount of credit you would like to add to a users account.
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var options = {
  ‘credit_amount’: 3.12
};

var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.consumeCredit(options, callback);

```

### **`buildfire.services.creditSystem.getBalance(function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.getBalance(callback);

```

### **`buildfire.services.creditSystem.getBundles(function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.getBundles(callback);

```

### **`buildfire.services.creditSystem.adjust(function (err, data) { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.creditSystem.getBundles(callback);

```