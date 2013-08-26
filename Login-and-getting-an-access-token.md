##Login

General information about the different Login grants can be found [here](https://github.com/osiam/server/wiki/OSIAM-Overview#oauth-20) in the OSIAM wiki (A more technical explanation can be found [here](https://github.com/osiam/server/wiki/api_documentation#oauth2)).

##Retrieving an AccessToken

The OSIAM connector4java gives you a easy way to retriev a org.osiam.client.oauth. **AccessToken** which will be needed if you want to access a protected resourcefor after the login.
 
**[Grant: password](https://github.com/osiam/server/wiki/api_documentation#resource-owner-password-credentials-grant)**

To retrieve an AccessToken Object first your have to create an org.osiam.client.connector. **OsiamConnector** Object.

```sh
OsiamConnector oConnector = new OsiamConnector.Builder("<YOUR_OSIAM_ADDRESS>").
     withClientId("<CLIENT_ID>").
     withClientSecret("<CLIENT_SECRET>").
     withGrantType(GrantType.PASSWORD).
     withUsername("<LOGIN_NAME>").
     withPassword("<PASSWORD>").build();
```
Now it is possible to retrieve a valid AccessToken

```sh
AccessToken accessToken = oConnector.retrieveAccessToken();
```
##AccessToken

After you retrieved a AccessToken you can have access to the following fields.

```sh
//start getting an AccessToken
OsiamConnector oConnector = new OsiamConnector.Builder("<YOUR_OSIAM_ADDRESS>").
     withClientId("<CLIENT_ID>").
     withClientSecret("<CLIENT_SECRET>").
     withGrantType(GrantType.PASSWORD).
     withUsername("<LOGIN_NAME>").
     withPassword("<PASSWORD>").build();
AccessToken accessToken = oConnector.retrieveAccessToken();
//end getting an AccessToken

//example code
accessToken.getToken(); //The string value of the token like 9eef2660-c87e-434f-a5b5-3e3b587b2793
accessToken.getScope(); //The Scope what this access token can do like GET, PULL, PUT, DELETE, email
accessToken.getExpiresIn(); //The seconds the AccessToken will be valid starting at the time this AccessToken Object was created
accessToken.getType(); //The type of the AccessToken
accessToken.isExpired(); // false if the AccessToken is still be valid an can be used to authorize  any action
```
