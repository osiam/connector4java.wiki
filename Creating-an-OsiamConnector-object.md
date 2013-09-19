To be able to log in, to create or to change users and groups, you need to create an org.osiam.client.connector **OsiamConnector** Object. You can do this by using the OsiamConnector.Builder().

## Scopes

You access token will have some scopes to grant access to the different procedures.
These scopes can be set in the OsiamConnector.Builder().

The possible scopes are

**GET** get Users/Groups, search Users/Groups, get actual User

**POST** create a User or a Group

**PUT** not used at the moment

**PATCH** update a User or a Group

**DELETE** delete a User or a Group

with **Scope.All** you can set all Scopes at once. If your OSIAM has a configuration that is other than these you can also provide the needed scopes by String like "GET POST PUT".

## Grants
The OsiamConnector supports 3 grants. The use of these will be descripted in detail in the following.

### Grant [password](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant)

For detailed information about this grant please see [here](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant).

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder(<YOUR_OSIAM_ADDRESS>)
     .setClientId(<CLIENT_ID>)
     .setClientSecret(<CLIENT_SECRET>)
     .setScope(Scope.<NEEDED_SCOPES>)
     .setGrantType(GrantType.PASSWORD)
     .setUsername(<LOGIN_NAME>)
     .setPassword(<PASSWORD>)
     .build();
```

### Grant [Client Credentials](https://github.com/osiam/server/wiki/api_documentation#client-credentials-grant)

For detailed information about this grant please see [here](https://github.com/osiam/server/wiki/api_documentation#client-credentials-grant).

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder(<YOUR_OSIAM_ADDRESS>)
     .setClientId(<CLIENT_ID>)
     .setClientSecret(<CLIENT_SECRET>)
     .setScope(Scope.<NEEDED_SCOPES>)
     .setGrantType(GrantType.CLIENT_CREDENTIALS)
     .build();
```

### Grant [authorization-code](https://github.com/osiam/server/wiki/api_documentation#authorization-code-grant)

For detailed information about this grant please see [here](https://github.com/osiam/server/wiki/api_documentation#authorization-code-grant).

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder(<YOUR_OSIAM_ADDRESS>)
     .setClientId(<CLIENT_ID>)
     .setClientSecret(<CLIENT_SECRET>)
     .setScope(Scope.<NEEDED_SCOPES>)
     .setGrantType(GrantType.CLIENT_AUTHORIZATION_CODE)
     .setClientRedirectUri(<CLIENT_REDIRECT_URI>)
     .build();
```