To be able to log in, to create or to change users and groups, you need to create an org.osiam.client.connector **OsiamConnector** Object. You can do this by using the OsiamConnector.Builder().

```sh
OsiamConnector osiamConnector = new OsiamConnector.Builder()
       .setAuthServerEndpoint(<AUTH_ENDPOINT_ADDRESS>)
       .setResourceServerEndpoint(<RESOURCE_ENDPOINT_ADDRESS>)
       .setClientId(<CLIENT_ID>)
       .setClientSecret(<CLIENT_SECRET>)
       .build();
```

in case you auth and your resource server are located at the same location and follow the specified naming convention you can also use:

```sh
OsiamConnector osiamConnector = new OsiamConnector.Builder()
       .setEndpoint(<SERVER_ENDPOINT_ADRESS>
       .setClientId(<CLIENT_ID>)
       .setClientSecret(<CLIENT_SECRET>)
       .build();
```

