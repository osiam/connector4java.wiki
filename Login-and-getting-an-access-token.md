##Login

For general information about the different login grants please see the [Overview of Osiam](https://github.com/osiam/server/wiki/OSIAM-Overview#oauth-20). A more technical explanation can be found in the [API documentation](https://github.com/osiam/server/wiki/api_documentation#oauth2).

Chapters:
- [Overview Access token](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#overview-access-token)
- [Retrieving an access token](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-access-token)
   - [Grant password and Client Credentials](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#grant-password-and-client-credentials)
   - [Grant authorization-code](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#grant-authorization-code)

##Overview Access token

After you retrieved an access token you have access to the following fields:

```sh
accessToken.getToken(); //The string value of the token like 9eef2660-c87e-434f-a5b5-3e3b587b2793
accessToken.getScope(); //The Scope what this access token can do like GET, PULL, PUT, DELETE, email
accessToken.getExpiresIn(); //The seconds the AccessToken will be valid starting at the time this AccessToken Object was created
accessToken.getType(); //The type of the AccessToken
accessToken.isExpired(); // false if the AccessToken is still be valid an can be used to authorize  any action
```

##Retrieving an access token


### Grant [password](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-password) and [Client Credentials](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-client-credentials)

The OSIAM Connector4java enables to retrieve org.osiam.client.oauth. **accessToken** which will be needed if you want to access protected resources, like a user address, after the login.
 
To retrieve an access token Object, you have to create an OsiamConnector Object first.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-password)

Now it is possible to retrieve a valid access token.

```sh
AccessToken accessToken = oConnector.retrieveAccessToken();
```

### Grant [authorization-code](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-authorization-code)

To get an access token with the grant authorization-code you need to do 2 steps.
First you need to redirect the visitor of your homepage to OSIAM. After the Visitor logged in you will retrieve an authentication code which you can change against an access token.

The general way to do this is the following:

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-authorization-code)

```sh
URI redirectURI = oConnector.getRedirectLoginUri();
// TODO redirect the User to the given URI
```

Now you can sit back and wait until the visitor logged in. After this the OSIAM server will return a response to your given redirect URI.

In case the Visitor authorize OSIAM to provide your requested Resources your will get the following header

```sh
<YOUR_REDIRECT_URI>?code=<THE_AUTHENTIFICATION_CODE> // For example: KkYz8C
```

in the case the visitor denieds the requested Resources you will get the following header

```sh
<YOUR_REDIRECT_URI>?error=access_denied&error_description=User+denied+access
```

After you got the authentification code you can exchange it into a access token

```sh
AccessToken accessToken = oConnector.retrieveAccessToken(<AUTHENTIFICATION_CODE>);	
```

It is also possible to retrieve the access token with the HttpResponse. In case the User denied you the access this method will throw an ForbiddenException.

```sh
AccessToken accessToken = oConnector.retrieveAccessToken(<HTTP_RESPONSE>);	
```

A complete simple Example written with Vertx can be found [here](https://github.com/osiam/connector4java/wiki/vertx-example)