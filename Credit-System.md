
# Overview

API accessible via the Buildfire plugin SDK that allows plugin developers to add and manage user credits. Credits can be managed and consumed via the API’s for in-app purchases.

The credit-system is scoped to each individual instance of a Buildfire app in which the user is currently logged into.

### Important Notes:
* The **user must be logged in** and authenticated for credit-system API calls to succeed.
* **One merchant is permitted** per each application.
* Bundles are configured through the Control Panel side of a Buildfire app and are not accessible through the SDK API.
* The following link is an example of how to create a plugin with the Buildfire credit-system API.
  
  **Examples included in demo plugin:**
  * Integration with the credit-system on the control panel side to add bundles.
  * A complete example of UI integrated with the credit-system API.

# Prerequisites

On the widget page or control page you need to include scripts/buildfire/services/creditSystem/credits.js:

``` <script src="../../../scripts/buildfire/services/credits/credits.js"></script> ```

# Methods

### **`buildfire.services.credits.purchase({},function (err, data) { });`**

This method will facilitate the purchasing of a bundle. When you call it your chosen payment provider will be called and credits will be deducted from the users balance within the credit system.

### arguments
* `options` : object
   * `bundle_id`: decimal, required
      * This property is the id of the bundle the user is purchasing.
   * `payment_provider`: string, required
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
  'bundle_id': '',
  ‘provider’: ‘stripe’,
  ‘stripe’: {
    ‘source_token’: ‘’
  }
};

var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.credits.purchase(options, callback);

```

### **`buildfire.services.credits.consumeCredit({},function (err, data) { });`**

Calling this method will subtract credits from the balance of a user.

### arguments
* `options` : object
   * `amount`: decimal, required
      * This property is the amount of credit you would like to add to a users account.
* `callback(err, data)`: required
   * function will be invoked after all files have been uploaded.
 
Example:

```
var options = {
  ‘amount’: 3.12
};

var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.credits.consumeCredit(options, callback);

```

### **`buildfire.services.credits.getUserDetails(function (err, data) { });`**

This method will retrieve the details of a users account.

### arguments
* `callback(err, data)`: required
   * function will be invoked after all bundles have been retrieved.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.credits.getUserDetails(callback);

```

### **`buildfire.services.credits.adjust(function (err, data) { });`**

This method can add or subtract credits from a users account.

### arguments
* `callback(err, data)`: required
   * function will be invoked after credit balance has been updated.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.credits.adjust(callback);

```

### **`buildfire.services.credits.getTransactionHistory(function (err, data) { });`**

This method returns the history of transactions for the currently logged in user.

### arguments
* `options`: object
   * `type`: string, required
     * Must be equal to either 'credit' or 'debit', default is blank and will show all transaction types.
   * `page_size`: int, required
     * Indicates the amount of results to return per call.
   * `page_index`: int, required
     * Indicates the partition of the pagination to return.
* `callback(err, data)`: required
   * function will be invoked after credit balance has been updated.
 
Example:

```
var callback = function(err, result){
console.log("callback" + JSON.stringify(result));
}

var options = {
  'type': 'credit',
  'page_size': 2,
  'page_index': 3
}

buildfire.services.credits.getTransactionHistory(options, callback);

```