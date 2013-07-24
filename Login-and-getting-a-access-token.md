To be able to get or to manipulate Users or Groups you need to retrieve a access token from Osiam.

## AccessToken

The connector4java API provides you a AccessToken Object with the following attributes:

```sh
AccessToken accessToken = getSomehow;
accessToken.getToken(); //The string value of the token like 9eef2660-c87e-434f-a5b5-3e3b587b2793
accessToken.getScope(); //The Scope what this access token can do like GET, PULL, PUT, DELETE, email
accessToken.getExpiresIn(); //The seconds the AccessToken will be valid starting at the time this AccessToken Object was created
accessToken.getType(); //The type of the AccessToken
accessToken.isExpired(); // false if the AccessToken is still be valid an can be used to authorize  any action
```

##Retrieving a AccessToken with different grant types

Like already explained in the [overview](https://github.com/osiam/connector4java/wiki/Connector4java-overview) OSIAM has 4 different grants.
These also result into different ways how to retrieve a AccessToken Object in the Java connector

**Grant: authorization_code**

`TODO`

**Grant: refresh-token**

`TODO`

**Grant: password**

To retrieve a org.osiam.client.oauth. **AccessToken** Object first your have to create a org.osiam.client.oauth. **AuthService** Object.

```sh
AuthService authService = new AuthService.Builder("<YOUR_OSIAM_ADRESS>/oauth/token").
     withClientId("<CLIENT_ID>").withClientSecret("<CLIENT_SECRET>").
     withGrantType(GrantType.PASSWORD).
     withUsername("<LOGIN_NAME>").
     withPassword("<PASSWORD>").build();
```
Now it is possible to retrieve a valid **AccessToken**

```sh
AccessToken accessToken = authService.retrieveAccessToken();
```

**Grant: client_credentials**
`TODO`