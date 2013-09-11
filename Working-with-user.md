To perform any actions with Users you always need an access token. How you can retrieve an access token is explained [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The User class that will be used by OSIAM and the java connector is org.osiam.resources.scim. **User**.
Detailed information about this class can be found [here](https://github.com/osiam/scim-schema/wiki).

Chapters:
- [User Object](https://github.com/osiam/connector4java/wiki/Working-with-user#user)
- [Create a User](https://github.com/osiam/connector4java/wiki/Working-with-user#create-a-user)
- [Delete a User](https://github.com/osiam/connector4java/wiki/Working-with-user#delete-a-user)
- [Update a User](https://github.com/osiam/connector4java/wiki/Working-with-user#update-a-user)
- [Retrieve a single User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)
- [Retrieve the currently logged in User by his access token](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-the-currently-logged-in-user-by-his-access-token)
- [Retrieve all User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-all-user)
- [Search for Users](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user)
 - [search string](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-search-string)
 - [by Query](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-query)
      - [braces](https://github.com/osiam/connector4java/wiki/Working-with-user#braces)

## User

The OSIAM Connector4Java is working with org.osiam.resources.scim. **User** Objects.

A new User can be created with his builder.

```h
User user = new User.Builder("<userName>")
                       .setPassword("<password>")
                       //...
                       .build();
```

Some variables of a User are

```h
String userName = user.getUserName();
String userId = user.getId(); //UUID
List<Address> adresses = user.getAddresses();
List<MultiValuedAttribute> emails = user.getEmails();
String password = user.getPassword(); // will always be null
//...
```

## Create a User

After you have a new User you can save him with 

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> User newUser = [create a new User](https://github.com/osiam/connector4java/wiki/Working-with-user#user)

```h
newUser = oConector.createUser(newUser, accessToken);
```

The returned User Object now also contains the id and the meta data of thew newly created User.

## Delete a User

To delete a User call

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
oConector.deleteUser(<USER_UUID>, accessToken);
```

## Update a User

In the livetime of a user you probably have to change his values several times. The OSIAM connector4Java provides you an easy an quick way to do this.
Even if you just want to update a single field or almost all fields.


Even if, for example, you want your change the address of all your employes because your company moved their is a easy ways to do this.

Following are some example you you can use the update methods.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

If you want to update a User you need tho know his id (UUID). For example by getting the already existing user.


> User existingUser = [get existing User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)

Now you can create a UpdateUser in which you can set all the attributes you want to change

```sh
UpdateUser updateUser = new UpdateUser.Builder()
 	    		        .updateNickname("newNickName")
        			.deleteEmail("existing@mail.com")
                                .deleteAddresses() //deletes all existing addresses
        			//...
        			.build();
```

After this you just have to call the updateUser method which will return the complete updated user.

```sh
User updatedUser = oConnector.updateUser(UUID.fromString(existingUser.getId()), updateUser, accessToken);
```

If you want to change the same attributes at several users you can call the method several time with different user id's and the same updateUser Object.


```sh
User updatedUser01 = oConnector.updateUser(userId01, updateUser, accessToken);
User updatedUser02 = oConnector.updateUser(userId02, updateUser, accessToken);
User updatedUser03 = oConnector.updateUser(userId03, updateUser, accessToken);
```

## Retrieve a single User
   
To retrieve a single User you need his UUID which is like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```sh
User user = oConnector.getUser(<USER_UUID>, accessToken);
```
(please watch the possible runtimeException which are explained in the Javadoc)

## Retrieve the currently logged in User by his access token

You can retrieve a logged in User by his access token, by using the getMe() method.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```sh
User user = oConnector.getMe(accessToken);
```
(please watch the possible runtimeException which are explained in the Javadoc)

## Retrieve all User

If you want to retrieve all User you can call the following

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
QueryResult<User> queryResult = oConnector.getAllUsers(accessToken);
int numberOfUsers = queryResult.getTotalResults();
for (User actUser : queryResult.Resources()) {
	//...
}
//...
```

## Search for User
If you want to search for existing User you can do this either with the provided builder or by providing a URL encoded search "where" string.
In both cases you will get a QueryResult described in the section [Retrieve all Users](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-user)

### Search for User by search string

by using the method 

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
QueryResult<User> result = oConnector.searchUsers(whereString, accessToken);
```

you can search for Users by providing a string with all where and grouping Criteria.

**Note:** The query string should be URL encoded!

(For a detailed example please have a look at [Retrieve all Users](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-user) and replace the first line under //example code with this example)

The following filter options are supported:
* eq = equals
* co = contains
* sw = starts with
* pr = present
* gt = greater than
* ge = greater equals
* lt = less than
* le = less equals

Some of the supported fields for searching a group are:
* id
* userName
* meta.created
* meta.lastModified
* meta.location
* meta.version
* meta.resourceType
* emails.value

For a detailed list of all supported fields please have a look at the scim schema of a User.

You can also call for example

```h
User_.Meta.created.toString();
```


### Search for User by Query

With the Query class you have a easy way to build a Query

```h
Query query = new Query.Builder(User.class).filter(new Query.Filter(User.class, User_.userName.equalTo("Marissa")))
                .sortOrder(SortOrder.ASCENDING).build();
```

with 

```h
String whereStatement = query.toString();
```

you can get and control the statement you have been building.

A complete example how you can search for a User is the following

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
Query.Filter filter = new Query.Filter(User.class, User_.Meta.created.lessThan(new Date()))
        .and(new Query.Filter(User.class, User_.userName.equalTo("Marissa")));
Query query = new Query.Builder(User.class).filter(filter)
                 .sortOrder(SortOrder.ASCENDING).build();
QueryResult<User> result = oConnector.searchUsers(query, accessToken);
```

#### braces
For more complex Querys you need to do this with braches you can do this with using a seperat Query for the inner query.

```h
Query.Filter innerFilter = new Query.Filter(User.class, User_.userName.equalTo("Marissa"))
.or(User_.userName.equalTo("Miller"));

Query.Filter mainQuery = new Query.Filter(User.class, User_.Meta.created.greaterThan(new Date()))
.and(innerFilter);
```

The result of this example will be 

**filter=meta.created gt "2011-10-10 00:00:00" and (userName eq "Marissa" or userName eq "Miller")**
