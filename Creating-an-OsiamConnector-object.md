To be able to log in, to create or to change users and groups, you need to create an org.osiam.client.connector **OsiamConnector** Object.

At the moment only the Grant **[password](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant)** is supported.

The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder("<YOUR_OSIAM_ADDRESS>")
     .setClientId("<CLIENT_ID>")
     .setClientSecret("<CLIENT_SECRET>")
     .setGrantType(GrantType.PASSWORD)
     .setUsername("<LOGIN_NAME>")
     .setPassword("<PASSWORD>")
     .build();
```