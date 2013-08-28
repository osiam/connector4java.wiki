To be able to login, to get or to change Users or Groups you need to create a org.osiam.client.connector **OsiamConnector** Object.

At the Moment the Grant **[password](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant)** is suported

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