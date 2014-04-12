The StringQueryBuilder is made to help you to build some string based queries. (All examples will be done with a query searching for Users. A search Query for Groups will be equivalent.)

A Query to be used with the OSIAM Server has be to UTF-8 encoded and also has to follow some rules. The StringQueryBuilder helps you to follow these rules and also will encode the given query strings.

The StringQueryBuilder follows the builder pattern used on many places at the connector and the scim schema, except that he will return a String after calling the build() method.

```
 String myQuery = new StringQueryBuilder()
                  // ...
                 .build();
```

With the StringQueryBuilder you are able to set all possible parameters of an query:

```
String myQuery = new StringQueryBuilder()
                  .setFilter("userName sw \"ma\"")
                  .setAttributes("userName, nickName, emails, address")
                  .setCount(50)
                  .setSortBy("userName")
                  .setSortOrder(SortOrder.ASCENDING)
                  .setStartIndex(2)
                  .build();
```

The result of this query will be:

```
 &filter=userName+sw+%22ma%22&attributes=userName%2C+nickName%2C+emails%2C+address&sortBy=userName&sortOrder=ascending&count=50&startIndex=2
```

This String now can be put into the search method of the connector:

```
osiamConnector.searchUsers(myQuery, <accessToken>);
```

