Welcome to the cws-python wiki!


Use Cases supported by the client:


***
_As a systems administrator_
_I can add a new user_
_so that he can store crypted files._

```
// CWS SOAP call to create a new User Account
addUser(adminCredential:bytes, userName:string, userCredential:bytes):
    // First, the data for the requesting user (must be the System Administrator)
    user = 'accountName="admin"'
    cred = 'credential=adminCredential'
    credtype = "PASSPHRASE"

    // Now the request specific details
    action = 'action="CREATE"'
    user = 'newAccountName=$userName'
    usercred = 'newAccountCredential=$userCredential'

    result = management.process(user, cred, credtype, action, user, usercred)

    if result.returnCode == 200: // HTTP Success
        return result.memberId
    else
        // Warning: 4xx: Request problem, see return message for details
        // Error 5xx: Internal CWS problem, may require Administrator support)
        log.error(result.returnMessage)
```
Return Codes:
 - 200: success
 - 401: Authorization warning, the requesting user could not be found
 - 403: Authentication warning, the request is not permitted for the requesting user
 - 405: Authentication warning, the request is not permitted for the requesting user
 - 406: Verification warning, request is missing information
 - 596: Constraint error, the account already exists

------------------------------

As a content editor
I can add a new workspace representing a new circle
so that all members of that workspace can read all files crypted within that workspace.

--------------------------------

As a workspace admin,
I can add a new user to my workspace 
so that user is automatically in the circle.

--------------------------
As a workspace admin,
I can remove a user from my workspace 
so that user is no longer in the circle.

--------------------------

As a content editor in a workspace(having a circle)
I can add a crypted file to that workspace
so that all others can read that file but noone else

--------------------------

As the asyncronous worker
I am creating previews for a file in a delayed fashion using the original users credentials
which I also store crypted 
so that every user having access to the file also has access to the previews.

-------------------------


As a member of a workspace supporting encryption (having a circle)
I can retrieve a crypted files in that workspace
to read it unencrypted.


------------------------------------

As a member of a workspace supporting encryption
I can delete a file in that workspace
to remove it without any trace from everyones access.

---------------------------------