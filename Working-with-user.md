To perform any actions with users you always need an access token. For retrieving an access token please see [Login and getting an access token](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token).

The user class that will be used by OSIAM and the Java Connector is org.osiam.resources.scim. **User**.
Detailed information about this class can be found at the [scim-schema wiki](https://github.com/osiam/scim-schema/wiki).

Chapters:
- [User Object](https://github.com/osiam/connector4java/wiki/Working-with-user#user)
- [Create a User](https://github.com/osiam/connector4java/wiki/Working-with-user#create-a-user)
- [Delete a User](https://github.com/osiam/connector4java/wiki/Working-with-user#delete-a-user)
- [Update a User](https://github.com/osiam/connector4java/wiki/Working-with-user#update-a-user)
- [Retrieve a single User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)
- [Retrieve the currently logged in User by his access token](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-the-current-logged-in-user-by-his-access-token)
- [Retrieve all User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-all-user)
- [Search for Users](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user)
 - [search string](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-search-string)
 - [by Query](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-query)
      - [braces](https://github.com/osiam/connector4java/wiki/Working-with-user#braces)

## User

The OSIAM Connector4Java is working with org.osiam.resources.scim. **User** Objects.

A new user can be created with his builder.

```h
User user = new User.Builder("<userName>")
                       .setPassword("<password>")
                       //...
                       .build();
```

Some variables of a user are:

```h
String userName = user.getUserName();
String userId = user.getId(); //UUID
List<Address> adresses = user.getAddresses();
List<Email> emails = user.getEmails();
String password = user.getPassword(); // will always be null
//...
```

## Create a User

After you have created a new user you can save him with: 

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> User newUser = [create a new User](https://github.com/osiam/connector4java/wiki/Working-with-user#user)

```h
newUser = oConector.createUser(newUser, accessToken);
```

Now the returned user object contains the ID and meta data of the newly created user.

## Delete a User

To delete a user call:

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
oConector.deleteUser(<USER_UUID>, accessToken);
```

## Update a User

The OSIAM Connector4Java provides an easy and quick way to change user data, whether you just want to update a single value or almost all of them.
It is easy to change data, even if you want to change the address of all your employees because your company moved.

The following examples show how you can use the update method:

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

If you want to update a user you need to know his ID (UUID). Get the ID with:


> User existingUser = [get existing User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)

Now you can create a UpdateUser and change his attributes:

```sh
UpdateUser updateUser = new UpdateUser.Builder()
 	    		        .updateNickname("newNickName")
 	    		        .deleteEmail("existing@mail.com")
 	    		        .deleteAddresses() //deletes all existing addresses
 	    		        //...
 	    		        .build();
```

After this you just have to call the UpdateUser method which will return the complete updated user:

```sh
User updatedUser = oConnector.updateUser(existingUser.getId(), updateUser, accessToken);
```

If you want to change the same attributes for several users you can call the method several times with different user ID's and the same UpdateUser Object.


```sh
User updatedUser01 = oConnector.updateUser(userId01, updateUser, accessToken);
User updatedUser02 = oConnector.updateUser(userId02, updateUser, accessToken);
User updatedUser03 = oConnector.updateUser(userId03, updateUser, accessToken);
```

## Retrieve a single User
   
To retrieve a single user you need his UUID (for example: 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4):

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```sh
User user = oConnector.getUser(<USER_UUID>, accessToken);
```
(please consider the possible runtimeException which are explained in the Javadoc)

## Retrieve the current logged in user by his access token

If you are looged in with the client scope and you try to retrieve the current logged user you will retrieve a ClonflictException.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```sh
// retrieves the basic data of the actual User
BasicUser basicUser = oConnector.getCurrentUserBasic(accessToken);
// retrieves the complete currently logged in User.
User user = oConnector.getCurrentUser(accessToken);
```

If you only need the basic User data like the userName or the Name, we would recommend to use the getCurrentUserBasic method since this one is more performant.


(please consider the possible runtimeException which are explained in the Javadoc)

## Retrieve all Users

If you want to retrieve all users you can call the following method:

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
SCIMSearchResult<User> searchResult = oConnector.getAllUsers(accessToken);
int numberOfUsers = searchResult.getTotalResults();
for (User actUser : searchResult.Resources()) {
	//...
}
//...
```

## Search for User
If you want to search for an existing user you can do this either with the provided builder or by providing a URL encoded search "where" string.
In both cases you will get a SCIMSearchResult described in the section [Retrieve all Users](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-user).

### Search for User by search string

To run a search for a user the following method can be used: 

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
SCIMSearchResult<User> result = oConnector.searchUsers(whereString, accessToken);
```

You can run a search for users by creating a string with all where- and group-criteria.

**Note:** The query string should be URL encoded!

(For a detailed example please have a look at [Retrieve all Users](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-user) and replace the first line under //example code with this example.)

The following filter options are supported:
* eq = equals
* co = contains
* sw = starts with
* pr = present
* gt = greater than
* ge = greater equals
* lt = less than
* le = less equals

Some of the supported fields for searching a group:
* id
* userName
* meta.created
* meta.lastModified
* meta.location
* meta.version
* meta.resourceType
* emails.value

For a detailed list of all supported fields please have a look at the scim schema of a [User](https://github.com/osiam/scim-schema/wiki/User) and [Groups](https://github.com/osiam/scim-schema/wiki/Groups).

**Example**

If you want to search for an email you can do this by calling

```
emails eq "example@example.de"
or
emails.value eq "example@example.de"
```

If you want to search for Users or Groups by String we recommend to use the [StringQueryBuilder](https://github.com/osiam/connector4java/wiki/StringQueryBuilder). Here you can also see some more examples.

### Search for User by Query

The Query class is an easy way to build a query:

**NOTE:** The Query class will be refactored in the near future. We have seen that in some circumstances it is hard to use and to understand. At the moment we recommend to use the String query functionality

```h
Query query = new Query.Builder(User.class).filter(new Query.Filter(User.class, User_.userName.equalTo("Marissa")))
                .sortOrder(SortOrder.ASCENDING).build();
```

With the following string you can open and control the statement you have built:

```h
String whereStatement = query.toString();
```

A complete example how you can run a search for a user is described below:

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
Query.Filter filter = new Query.Filter(User.class, User_.Meta.created.lessThan(new Date()))
        .and(new Query.Filter(User.class, User_.userName.equalTo("Marissa")));
Query query = new Query.Builder(User.class).filter(filter)
                 .sortOrder(SortOrder.ASCENDING).build();
SCIMSearchResult<User> result = oConnector.searchUsers(query, accessToken);
```

#### Braces
Braces are needed to create more complex queries by using a separate query for the inner one:

```h
Query.Filter innerFilter = new Query.Filter(User.class, User_.userName.equalTo("Marissa"))
.or(User_.userName.equalTo("Miller"));

Query.Filter mainQuery = new Query.Filter(User.class, User_.Meta.created.greaterThan(new Date()))
.and(innerFilter);
```

The result of this example will be:

**filter=meta.created gt "2011-10-10 00:00:00" and (userName eq "Marissa" or userName eq "Miller")**
