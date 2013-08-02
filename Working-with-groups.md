To perform any actions with Groups you always need a access token. How you can retrieve a access token can be seen [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The Group which will be used by OSIAM and the java connector is a org.osiam.resources.scim. **Group**.
For more detailed information about this, please click [here](https://github.com/osiam/scim-schema/wiki)

## Retrieve a single Group
   
To retrieve a single Group you need his id which is a UUID like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.
You also need a valid [AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#accesstoken).
If you have these both parameters you need to create a org.osiam.client **OsiamGroupService** Object.

```sh
OsiamGroupService service = new OsiamGroupService.Builder("<OSIAM_SERVER_ADDRESS>").build();
```

with this it is possible to get a Group

```sh
Group group = service.getGroupByUUID(<GROUP_UUID>, validAccessToken);
```
(please watch the possible runtimeException which are explained in the Javadoc)

## Retrieve all Groups

If you want to retrieve all Groups (max 100 at the moment) you can call the following

```h
//start getting an AccessToken
AuthService authService = new AuthService.Builder("<YOUR_OSIAM_ADDRESS>").
     withClientId("<CLIENT_ID>").
     withClientSecret("<CLIENT_SECRET>").
     withGrantType(GrantType.PASSWORD).
     withUsername("<LOGIN_NAME>").
     withPassword("<PASSWORD>").build();
AccessToken accessToken = authService.retrieveAccessToken();
//end getting an AccessToken

//start getting a GroupService
OsiamGroupService service = new OsiamGroupService.Builder("<OSIAM_SERVER_ADDRESS>").build();
//end getting a GroupService

//example code
QueryResult queryResult = service.getAllGroups(accessToken);
int numberOfGroups = queryResult.getTotalResults();
for (Group actGroup : queryResult.Resources()) {
	//...
}
//...
```

## Group
After a Group instance was retrieved you can access his parameters.

```h
//start getting a Group
OsiamGroupService service = new OsiamGroupService.Builder("<OSIAM_SERVER_ADDRESS>").build();
Group group = service.getGroupByUUID(<GROUP_UUID>, validAccessToken);
//end getting a Group

//example code
String displayName = group.getDisplayName();
//...
```