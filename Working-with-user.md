To perform any actions with Users you always need a access token. How you can retrieve a access token can be seen [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The User which will be used by OSIAM and the java connector is a org.osiam.resources.scim. **User**.
For more detailed information about this, please click [here](https://github.com/osiam/scim-schema/wiki)

Chapters:
- [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)
- [User Object](https://github.com/osiam/connector4java/wiki/Working-with-user#user)
- [Retrieve a single User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-a-single-user)
- [Retrieve all User](https://github.com/osiam/connector4java/wiki/Working-with-user#retrieve-all-user)
- [Search for Users](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user)
 - [search string](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-search-string)
 - [by QueryBuilder](https://github.com/osiam/connector4java/wiki/Working-with-user#search-for-user-by-querybuilder)
      - [braces](https://github.com/osiam/connector4java/wiki/Working-with-user#braces)
      - [sorting By](https://github.com/osiam/connector4java/wiki/Working-with-user#sorting-by)

## OsiamUserService
To get or to search for User you need to create a OsiamUserService Object.

> AccessTocken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
OsiamUserService service = new OsiamUserService.Builder("<OSIAM_SERVER_ADDRESS>").build();
```

## User
After a User instance was retrieved you can access his parameters.


> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamUserService service = new [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)

```h
//start getting an User
User user = service.getUserByUUID(<USER_UUID>, validAccessToken);
//end getting an User

//example code
String userName = user.getUserName();
String userId = user.getId();
List<Address> adresses = user.getAddresses();
List<MultiValuedAttribute> emails = user.getEmails();
String password = user.getPassword(); // will always be null
//...
```

## Retrieve a single User
   
To retrieve a single User you need his id which is a UUID like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.


> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamUserService service = new [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)

```sh
User user = service.getUserByUUID(<USER_UUID>, accessToken);
```
(please watch the possible runtimeException which are explained in the Javadoc)

## Retrieve all User

If you want to retrieve all User you can call the following

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamUserService service = new [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)

```h
QueryResult<User> queryResult = service.getAllUsers(accessToken);
int numberOfUsers = queryResult.getTotalResults();
for (User actUser : queryResult.Resources()) {
	//...
}
//...
```

## Search for User
If you want to search for existing User you can do this either with the provided builder or by providing a search "where" string.
In both cases you will get in return a QueryResult described in the section [Retrieve all Users](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-user)

### Search for User by search string

by using the method 

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamUserService service = new [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)

```h
QueryResult<User> result = service.searchUsers(whereString, accessToken);
```

you can search for Users by providing a string with all where and grouping Criteria.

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

(For a detailed list of all supported fields please have a look the scim schema of a group.)

### Search for User by QueryBuilder

With the QueryBuilder you have a easy way to build a Query

```h
QueryBuilder queryBuilder = new QueryBuilder(User.class);
queryBuilder.query("userName").equalTo("Marissa")
      .and("meta.created").greaterEquals("2011-10-10 00:00:00")
      .or("meta.created").lessThan("2013-10-10 00:00:00");
```

with 

```h
String whereStatement = queryBuilder.build().toString();
```

you can get and control the where statement you have been building.

A complete example how you can search for a User is the following

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamUserService service = new [OsiamUserService](https://github.com/osiam/connector4java/wiki/Working-with-user#osiamuserservice)

```h
QueryBuilder queryBuilder = new QueryBuilder(User.class);
queryBuilder.query("userName").equalTo("Marissa")
      .and("meta.created").greaterEquals("2011-10-10 00:00:00")
      .or("meta.created").lessThan("2013-10-10 00:00:00")
      .sortOrderAscending();
QueryResult<User> result = service.searchUsers(queryBuilder, accessToken);
```

#### braces
If for more complex Querys you need to do this with braches you can do this with using a seperat QueryBuild for the inner query.

```h
QueryBuilder innerQuery = new QueryBuilder(User.class);
innerQuery.filter("userName").equalTo("Marissa").or("userName").equalTo("Miller");

QueryBuilder mainQuery = new QueryBuilder(User.class);
mainQuery.filter("meta.created").greaterThan("2011-10-10 00:00:00").and(innerQuery);
```

The result of this example will be 

**filter=meta.created gt "2011-10-10 00:00:00" and (userName eq "Marissa" or userName eq "Miller")**

#### sorting By
If you want to add some sorting Columns you can do this 2 ways

```h
QueryBuilder mainQuery = new QueryBuilder(User.class);
mainQuery.sortBy("meta.created", "userName");
```

or

```h
QueryBuilder mainQuery = new QueryBuilder(User.class);
mainQuery.sortBy("meta.created")
         .sortBy("userName");
```