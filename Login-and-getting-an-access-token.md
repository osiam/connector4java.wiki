##Login

The OSIAM connector4java  provides you 3 different types of login. Which login you can or have to use depend on your need and on your rights at the OSIAM client.

OSIAM knows 3 different login grants which can be used by the connector.

(code example will be shown below)

**Grant: authorization_code**

This is the basic level. If you have this access Level you can redirect the User to the OSIAM server. After the user has entered his user name and password OSIAM will ask him if it is allowed to give your application the grants you requested. If the user say "yeah sure" OSIAM will give you a authentication code. With the help of this authentication code and a secret it is possible for your application to get a access token (like if you would use "login over facebook").
Like this the User can be sure that no phishing has been done and so the homepage where the User will be redirected is the on he wants to go.

**Grant: password**

If you have the grant **password** you are able to login "directly" into OSIAM. You can use this if you want to have your own login page. After the User provided you his login name and password you login into OSIAM without the need to redirect the User to OSIAM. 

(This also can be used if you want to test your application since no user action is needed.)

**Grant: client_credentials**

The grant **client_credentials** is similar to the grant **password**. The different is, that with **password** you login as a specific user. With **client_credentials** you login as your application. So no User data is needed.

(This also can be used if you want to test your application since no user action is needed.)

## AccessToken

After you logged in OSIAM will provide you a AccessToken. With the help of this AccessToken it is possible for you to prove your identity in later calls.

Grant: authorization_code

After the user is redirected to the OSIAM server and authorized your application to use his user data, OSIAM will not provide you directly a AccessToken. To avoid pishing OSIAM will provide you a authentication 
The AccessToken is time limited. After the time expired the token will not be valid anymore.
In this case you have to get a new one.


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