The Connector4java is a Connector for [OSIAM](https://github.com/osiam/server/wiki) to provide a easy to use Java API which can be used for any User logins and or to administrate your Users and or Groups and their interactions.

If you want to get any information from OSIAM needs to know if you allowed to access the Resources at the actual point of time. For this purpose OSIAM provides a time limited access token.

The connector4java API provides you a easy way to retriev this token on different ways depending on your rights at the OSIAM server.

More information about the login, retrieving a access token and the possible grants can be found [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token).

## What can be done with the connector?

### [Login](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token)

- Login by redirecting the User to OSIAM where he can login himself, so you don't need to do "anything"
- Login by providing the Users user name and password, if you want to have your own login page
- Login as client without the need of any User credentials 

### [AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token)

- Retrieving a AccessToken after the User or you as client loges in
- Refreshing a expired AccessToken (can also be done automatic)
- Knowing if the actual AccessToken is still valid
- Knowing the scopes (rights) of your actual AccessToken

### [User](https://github.com/osiam/connector4java/wiki/Working-with-user)

- retrieve a single User
- retrieve a ordered/grouped list of users based on different search paramters (the returned List contains all Users or part of the List)
- create a new User
- update a User
- delete a User

### Groups
- retrieve a single Group
- retrieve all Users of a single Group
- retrieve all Groups (the returned list contains all Groups or part of the List)
- create a new Group
- update a Group
- delete a Group
- put a User into a single Group
- remove a User from a single Group