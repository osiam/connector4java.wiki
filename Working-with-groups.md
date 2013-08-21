To perform any actions with Groups you always need a access token. How you can retrieve a access token can be seen [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The Group which will be used by OSIAM and the java connector is a org.osiam.resources.scim. **Group**.
For more detailed information about this, please click [here](https://github.com/osiam/scim-schema/wiki)

Chapters:
- [OsiamGroupService](https://github.com/osiam/connector4java/wiki/_preview#osiamgroupservice)
- [Group Object](https://github.com/osiam/connector4java/wiki/_preview#group)
- [Retrieve a single Group](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-a-single-group)
- [Retrieve all Groups](https://github.com/osiam/connector4java/wiki/Working-with-groups#retrieve-all-groups)
- [Search for groups](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups)
 - [by search string](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups-by-search-string)
 - [by Query](https://github.com/osiam/connector4java/wiki/Working-with-groups#search-for-groups-by-query)
      - [braces](https://github.com/osiam/connector4java/wiki/Working-with-groups#braces)

## OsiamGroupService
To get or search for groups you need to create an OsiamGroupService object.

> AccessTocken accessToken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

```h
OsiamGroupService service = new OsiamGroupService.Builder("<OSIAM_SERVER_ADDRESS>").build();
```

## Group
After a Group instance was retrieved you can access his parameters.

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamGroupService service = new [OsiamGroupService](https://github.com/osiam/connector4java/wiki/Working-with-groups#osiamgroupservice)

```h
String displayName = group.getDisplayName();
//...
```

## Retrieve a single Group
   
To retrieve a single Group you need his id which is a UUID like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamGroupService service = new [OsiamGroupService](https://github.com/osiam/connector4java/wiki/Working-with-groups#osiamgroupservice)

```sh
Group group = service.getGroupByUUID(<GROUP_UUID>, accessToken);
```
(beware of the possible runtimeException which are explained in the Javadoc)

## Retrieve all Groups

If you want to retrieve all Groups you can call the following

> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamGroupService service = new [OsiamGroupService](https://github.com/osiam/connector4java/wiki/Working-with-groups#osiamgroupservice)

```h
QueryResult<Group> queryResult = service.getAllGroups(accessToken);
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
QueryResult<Group> result = service.searchGroups(whereString, accessToken);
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
Query.Builder queryBuilder = new Query.Builder(Group.class);
queryBuilder.filter("displayName").equalTo("<GROUP_NAME>")
      .and("meta.created").greaterEquals("2011-10-10 00:00:00")
      .or("meta.created").lessThan("2013-10-10 00:00:00");
```

with 

```h
String whereStatement = queryBuilder.build().toString();
```

you can get and control the where statement you have been building.

A complete example how you can search for a Groups is the following


> AccessTocken accessTocken = [Retrieving an AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-accesstoken)

> OsiamGroupService service = new [OsiamGroupService](https://github.com/osiam/connector4java/wiki/Working-with-groups#osiamgroupservice)

```h
Query.Builder queryBuilder = new Query.Builder(Group.class);
queryBuilder.filter("displayName").equalTo("<GROUP_NAME>")
      .and("meta.created").greaterEquals("2011-10-10 00:00:00")
      .or("meta.created").lessThan("2013-10-10 00:00:00")
      .sortBy("displayName")
      .sortOrder(SortOrder.ASCENDING);
QueryResult<Group> result = service.searchGroups(queryBuilder.build(), accessToken);
```

#### braces
For more complex Querys you have to do this with braches you can do this with using a seperat Query for the inner query.

```h
Query.Builder innerQuery = new Query.Builder(Group.class);
innerQuery.filter("displayName").equalTo("group01").or("displayName").equalTo("group02");

Query.Builder mainQuery = new Query.Builder(Group.class);
mainQuery.filter("meta.created").greaterThan("2011-10-10 00:00:00").and(innerQuery);
```

The result of this example will be 

**filter=meta.created gt "2011-10-10 00:00:00" and (displayName eq "group01" or displayName eq "group02")**