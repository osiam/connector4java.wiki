To perform any actions with Groups you always need a access token. How you can retrieve a access token can be seen [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The Group which will be used by OSIAM and the java connector is a org.osiam.resources.scim. **Group**.
For more detailed information about this, please click [here](https://github.com/osiam/scim-schema/wiki)

Chapters:
- [Group Object](https://github.com/osiam/connector4java/wiki/_preview#group)
- [Creating a Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#creating-a-group)
- [Deleting a Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#deleting-a-group)
- [Update a Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#update-a-group)
- [Retrieve a single Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-a-single-group)
- [Retrieve all Groups](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-all-groups)
- [Search for groups](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups)
 - [by search string](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups-by-search-string)
 - [by Query](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups-by-query)
      - [braces](https://github.com/osiam/connector4java/wiki/Working-with-groups#braces)

## Group
The OSIAM Connector4Java is working with org.osiam.resources.scim. **Group** Objects.

A new Group can be created with his builder.

```h
Group group = new Group.Builder()
                .setDisplayName(<DisplayName>)
                //...
                .build();
```

Some variables of a Group are

```h
String displayName = group.getDisplayName();
Set<MultiValuedAttribute> members = group.getMembers();
//...
```

## Create a Group

After you have a new Group you can save it with 

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> Group newGroup = [create a new Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#group)

```h
newGroup = oConector.createGroup(newGroup, accessToken);
```

The returned Group Object now also contains the id and the meta data of thew newly created Group.

## Delete a Group

To delete a Group call

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
oConector.deleteGroup(<GROUP_UUID>, accessToken);
```

## Update a Group

In the livetime of a group you probably have to change his values and members several times. The OSIAM connector4Java provides you an easy an quick way to do this.


Even if, for example, you want to add one User to all Groups their is a easy ways to do this.

Following are some example you you can use the update methods.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

If you want to update a Group you need tho know his id (UUID). For example by getting the already existing group.


> Group existingGroup = [get existing Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-a-single-group)

Now you can create a UpdateGroup in which you can set all the attributes you want to change

```sh
UpdateGroup updateGroup = new UpdateGroup.Builder()
 	    		        .updateDisplayName("newDisplayName")
                                .deleteMembers() //deletes all existing members
                                .addMember(<userUUID>)
                                .addMember(<groupUUID>)
        			//...
        			.build();
```

After this you just have to call the updateGroup method which will return the complete updated group.

```sh
Group updatedGroup = oConnector.updateGroup(UUID.fromString(existingGroup.getId()), updateGroup, accessToken);
```

If you want to change the same attributes at several groups you can call the method several time with different group id's and the same updateGroup Object.


```sh
Group updatedGroup01 = oConnector.updateGroup(groupId01, updateGroup, accessToken);
Group updatedGroup02 = oConnector.updateGroup(groupId02, updateGroup, accessToken);
Group updatedGroup03 = oConnector.updateGroup(groupId03, updateGroup, accessToken);
```

## Retrieve a single Group
   
To retrieve a single Group you need his id which is a UUID like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```sh
Group group = oConnector.getGroup(<GROUP_UUID>, accessToken);
```
(beware of the possible runtimeException which are explained in the Javadoc)

## Retrieve all Groups

If you want to retrieve all Groups you can call the following

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
QueryResult<Group> queryResult = oConnector.getAllGroups(accessToken);
int numberOfGroups = queryResult.getTotalResults();
for (Group actGroup : queryResult.Resources()) {
	//...
}
//...
```
## Search for groups
If you want to search existing groups you can do this either with the provided builder or by providing a search "where" string.
In both cases you will get in return a QueryResult described in the section [Retrieve all Groups](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-groups)

## Search for groups by search string

by using the method 

```h
QueryResult<Group> result = oConnector.searchGroups(whereString, accessToken);
```

you can search for groups by providing a string with all where and grouping Criteria.

**Note:** The query string should be URL encoded!

(For a detailed example please have a look at [Retrieve all Groups](https://github.com/osiam/connector4java/wiki/_preview#retrieve-all-groups) and replace the first line under //example code with this example)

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
* displayName
* meta.created
* meta.lastModified
* meta.location
* meta.version
* meta.resourceType

(For a detailed list of all supported fields please have a look at the scim schema for groups.)

## Search for Groups by Query

With the Query class you have an easy way to build a Query

```h
Query query = new Query.Builder(Group.class).filter(new Query.Filter(Group.class, Group_.displayName.equalTo("Group01")))
                .sortOrder(SortOrder.ASCENDING).build();
```

with 

```h
String whereStatement = query.toString();
```

you can get and control the where statement you have been building.

A complete example how you can search for a Groups is the following


> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object)

> AccessToken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
Query.Filter filter = new Query.Filter(Group.class, Group_.Meta.created.lessThan(new Date()))
        .and(new Query.Filter(Group.class, Group_.displayName.equalTo("Group01")));
Query query = new Query.Builder(Group.class).filter(filter)
        .sortOrder(SortOrder.ASCENDING).build();
QueryResult<Group> result = oConnector.searchGroups(query, accessToken);
```

#### braces
For more complex Querys you have to do this with braches you can do this with using a seperat Query for the inner query.

```h
Query.Filter innerFilter = new Query.Filter(Group.class, Group_.displayName.equalTo("group01"))
.or(Group_.displayName.equalTo("group02"));

Query.Filter mainQuery = new Query.Filter(Group.class, Group_.Meta.created.greaterThan(new Date()))
.and(innerFilter);
```

The result of this example will be 

**filter=meta.created gt "2011-10-10 00:00:00" and (displayName eq "group01" or displayName eq "group02")**
