The Connector4java is a Connector for [OSIAM](https://github.com/osiam/server) to provide a easy to use Java API which can be used for any User logins.

With the help of the API it is possible to get access to the User/Groups stored in the connected OSIAM server.

To get access to any User Data you need to retrieve a access token from OSIAM. OSIAM will provide your a access after a successful login. A access token will look like this: 9eef2660-c87e-434f-a5b5-3e3b587b2793. The way how you can retrieve a access token can depend of your given grants in OSIAM.

OSIAM has four different grants
- authorization_code
- refresh-token
- password
- client_credentials

##Login

**Grant: authorization_code**

This is the basic level. If you have this access Level you can redirect the User to the OSIAM server. After the user has entered his user name and password OSIAM will ask him if it is allowed to give your application the grants you requested. If the user say "yeah sure" OSIAM will give you a authentication code. With the help of this authentication code and a secret it is possible to get a access token (like if you would use the facebook login).
Like this the User can be sure that no phishing has been done the the homepage where the User will be redirected is the on he wants to go.

**Grant: refresh-token**

A access token has a limited live span. If the access token is not valid anymore you have to get a new access token. If have the grant **refresh-token** you can get a new access token on basis of the old one. I you don't have this right, the user has to login again.

**Grant: password**

If you have the grant **password** you are able to retrieve a access token without the need to redirect the user to the OSIAM server. To do this you have to provide the user name and the password. This can be used if the user "trusts" you and provides his password to you. 

(This also can be used if you want to test your application since no user action is needed.)

**Grant: client_credentials**

The grant **client_credentials** is similar to the grant **password**. The different is, that with **password** you login as a specific user. With **client_credentials** you login as your application. So no User is needed.

(This also can be used if you want to test your application since no user action is needed.)

## What can be done?

After you retrieved a access token you can do the following things with the OSIAM Connector4Java

### User

- retrieve a single User
- retrieve a list of users based on different search paramters
- retrieve a part of a list (for example you have 1000 Users and want to get the user 50-60)
- create a new User
- update a User
- delete a User

### Groups
- retrieve a single Group
- retrieve all Users of a single Group
- retrieve all Groups
- retrieve a part of a list (for example you have 50 Groups and want to get the groups 30-40)
- create a new Group
- update a Group
- delete a Group
- put a User into a single Group
- remove a User from a single Group