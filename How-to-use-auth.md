Auth is used **to login and to register on the BuildFire auth server**. This article goes through the steps for using auth.

Methods:
# buildfire.auth.login([options], callback);
This method will check if the current user is logged in or not if not will buildfire.js will open the login UI.
 
_arguments_
* options, _default: null .. not used._
* callback it’s a callback function after successfully login or registration.

# buildfire.auth.logout();
This method do logout from auth.

_arguments_
* options, _default: null .. not used._
* callback it’s a callback function after successfully login or registration.


# buildfire.auth.getCurrentUser(callback);
This method gives the current loggedin user.

_arguments_
* callback it’s a callback function contains the current loggedin user.

# buildfire.auth.onLogin(callback, [allowMultipleHandlers]);
This method allows you to pass a callback function that is called whenever the user is logged in. 

_arguments_
* callback it’s a callback function contains the current loggedin user.
* allowMultipleHandlers: optional bool param that tells the method to override all other handlers. Default false

# buildfire.auth.onLogout(callback, [allowMultipleHandlers]);
This method allows you to pass a callback function that is called whenever the user is logged out. 

_arguments_
* callback it’s a callback function contains the current loggedin user.
* allowMultipleHandlers: optional bool param that tells the method to override all other handlers. Default false