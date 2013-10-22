##Login

For general information about the different OAuth 2.0 grant types please see the [Overview of Osiam](https://github.com/osiam/server/wiki/OSIAM-Overview#oauth-20). A more technical explanation can be found in the [API documentation](https://github.com/osiam/server/wiki/api_documentation#oauth2).

Table of contents
- [Access token overview](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#access-token-overview)
- [Retrieving an access token](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#retrieving-an-access-token)
   - [Authorization Code Grant](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#authorization-code-grant)
   - [Resource Owner Password Credentials Grant](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#resource-owner-password-credentials-grant)
   - [Client Credentials Grant](https://github.com/osiam/connector4java/wiki/Login-and-getting-an-access-token#client-credentials-grant)

##Retrieving an access token

In a trusted environment getting an access token from the OAuth 2.0 server implies a successful login of the user. 

### [Authorization code grant](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-authorization-code)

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

### [Resource Owner Password Credentials Grant](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-password) and [Client Credentials Grant](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-client-credentials)

The OSIAM Connector4java allows you to retrieve an **org.osiam.client.oauth.accessToken**. The access token is required to access protected resources like an user's e-mail address.
 
To retrieve an access token Object, you have to create an OsiamConnector Object first.

> OsiamConnector oConnector = [Retrieving an OsiamConnector](https://github.com/osiam/connector4java/wiki/Creating-an-OsiamConnector-object#grant-password)

Now it is possible to retrieve a valid access token.

```sh
AccessToken accessToken = oConnector.retrieveAccessToken();
```

##Access token overview

On the access token object you can use the following methods:

```sh
accessToken.getToken(); //The string value of the token like 9eef2660-c87e-434f-a5b5-3e3b587b2793
accessToken.getScope(); //The Scope(s) of the token 
accessToken.getExpiresIn(); //The TTL for the access token
accessToken.getType(); //The type of the AccessToken
accessToken.isExpired(); //Returns true if the access token is already expired
```