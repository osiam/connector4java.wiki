The Connector4java is a Connector for [OSIAM](https://github.com/osiam/server/wiki) to provide a easy to use Java API which can be used for any User logins and or to administrate your Users and or Groups and their interactions.

If you want to get any information from OSIAM needs to know if you allowed to access the Resources at the actual point of time. For this purpose OSIAM provides a time limited access token.

The connector4java API provides you a easy way to retriev this token on different ways depending on your rights at the OSIAM server.

More information about the login, retrieving a access token and the possible grants can be found [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token).

## What can be done with the connector?

### [Login](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#login)

- Login by providing the Users user name and password, if you want to have your own login page

### [AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

- Retrieving a AccessToken after the User or you as client loges in
- Knowing if the actual AccessToken is still valid
- Knowing the scopes (rights) of your actual AccessToken

### [User](https://github.com/osiam/connector4java/wiki/Working-with-user)

- [retrieve a single User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)
- [retrieve the currently logged in User by his access token](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-the-currently-logged-in-user-by-his-access-token)

### [Group](https://github.com/osiam/connector4java/wiki/Working-with-groups)

- [retrieve a single Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-a-single-group)