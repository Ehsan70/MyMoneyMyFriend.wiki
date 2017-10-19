# ASP.NET Identity Framework
Allows us to add feature where users can register and login with password.

## Components 
## User Entity
Will inherit from a base class from the Identity Framework. The base class has username and Email. We could add other properties.  

## UserStore\<T\>
User Entity class is plugged into a user store class provided by the identity framework.
Our class talks to this class to create users and validates the passwords. Ultimately, UserStore talks to a database.  
## IdentifyDb\<T\>
User Entity class is plugged into IdentityDb class. This class uses entity framework dbContext to do the database work.

IdentityDb and UserStore work together to store user information and validate the user passwords. 

## SignInManager
It will sign in a user once the password is validated. With forms authentication signin and sign out is managing a cookie. When we tell the login manager sign in a specific user, signin manager issues a cookie to user’s browser and browser sends this cookie on every subsequent request.  

## Identity Middleware
Reading the cookie and identifying the user happens in this class. Also it help to make sure the user doesn't see an empty page with 401 response.  
