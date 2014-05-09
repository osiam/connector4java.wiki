To be able to log in, to create or to change users and groups, you need to create an org.osiam.client.connector **OsiamConnector** Object. You can do this by using the OsiamConnector.Builder().


## Grants
The OsiamConnector supports 3 grants. The use of these will be descripted in detail in the following.

For more detailed description please click [here](https://github.com/osiam/server/wiki/api_documentation#supported-grants)

### Resource Owner Password Credentials Grant

For detailed information about this grant please see [here](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant).

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder(<YOUR_OSIAM_ADDRESS>)
     .setClientId(<CLIENT_ID>)
     .setClientSecret(<CLIENT_SECRET>)
     .setScope(Scope.<NEEDED_SCOPES>)
     .setGrantType(GrantType.RESOURCE_OWNER_PASSWORD_CREDENTIALS)
     .setUsername(<LOGIN_NAME>)
     .setPassword(<PASSWORD>)
     .build();
```

### Client Credentials Grant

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

### Authorization Code Grant

For detailed information about this grant please see [here](https://github.com/osiam/server/wiki/api_documentation#authorization-code-grant).

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder(<YOUR_OSIAM_ADDRESS>)
     .setClientId(<CLIENT_ID>)
     .setClientSecret(<CLIENT_SECRET>)
     .setScope(Scope.<NEEDED_SCOPES>)
     .setGrantType(GrantType.AUTHORIZATION_CODE)
     .setClientRedirectUri(<CLIENT_REDIRECT_URI>)
     .build();
```