To do any actions with Users you always need a access token. How you can retrieve a access token can be seen [here](https://github.com/osiam/connector4java/wiki/Login-and-getting-a-access-token).

The User which will be used by OSIAM and the java connector is a org.osiam.resources.scim. **User**.
For more detailed information about this, please click [here](https://github.com/osiam/scim-schema/wiki)

## Retrieve a single User
   
To retrieve a single User you need his id which is a UUID like 94bbe688-4b1e-4e4e-80e7-e5ba5c4d6db4.
You also need a valid [AccessToken](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#accesstoken).
If you have these both parameters you need to create a org.osiam.client **OsiamUserService** Object.

```sh
OsiamUserService service = new OsiamUserService.Builder(endpointAddress).build();
```

with this it is possible to get a User

```sh
User user = service.getUserByUUID(<USER_UUID>, validAccessToken);
```
(please watch the possible runtimeException which are explained in the Javadoc)

## Password of a User
Since the password is a critical part of the User data it is possible to set this, with the needed rights, but not to retrieve this. The password will always be null in the SCIM User.