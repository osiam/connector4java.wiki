To be able to login, to get or to change Users or Groups you need to create a org.osiam.client.connector **OsiamConnector** Object.


The OsiamConnector can be created using his builder. 

```sh
OsiamConnector oConnector = new OsiamConnector.Builder("<YOUR_OSIAM_ADDRESS>").
     clientId("<CLIENT_ID>").
     clientSecret("<CLIENT_SECRET>").
     grantType(GrantType.PASSWORD).
     username("<LOGIN_NAME>").
     password("<PASSWORD>")
     .build();
```