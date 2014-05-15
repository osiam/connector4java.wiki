The OSIAM Connector4Java provides different own exceptions to provide a easy way to handle the different reasons of failure.

Each Exception contains a individual code and a Exception message.

The exceptions are:

- [OsiamClientException](https://github.com/osiam/connector4java/wiki/Exceptions-1.0#osiamclientexception)
  - [InvalidAttributeException](https://github.com/osiam/connector4java/wiki/Exceptions-1.0#invalidattributeexception)
  - [ConnectionInitializationException](https://github.com/osiam/connector4java/wiki/Exceptions-1.0#connectioninitializationexception)
  - [OsiamRequestException] (https://github.com/osiam/connector4java/wiki/Exceptions-1.0#osiamrequestexception)
     - [ConflictException] (https://github.com/osiam/connector4java/wiki/Exceptions-1.0#conflictexception)
     - [ForbiddenException] (https://github.com/osiam/connector4java/wiki/Exceptions-1.0#forbiddenexception)
     - [NoResultException] (https://github.com/osiam/connector4java/wiki/Exceptions-1.0#noresultexception)
     - [UnauthorizedException] (https://github.com/osiam/connector4java/wiki/Exceptions-1.0#unauthorizedexception)



- [Individual Errormessages and codes](https://github.com/osiam/connector4java/wiki/Exceptions-1.0#wiki-error-messages-and-codes)

## OsiamClientException

OsiamClientException is the base exception and extends RuntimeException.

### InvalidAttributeException

The InvalidAttributeException extends the OsiamClientException and will be thrown if an invalid argument has been given (e.g. an AccessToken that is null).

### ConnectionInitializationException

The ConnectionInitializationException extends the OsiamClientException and will be thrown if no connection to the OSIAM server could be created.

### OsiamRequestException

The OsiamRequestException extends the OsiamClientException. It is the base exception of all exceptions that indicate that the connection to the server was successful but something else went wrong. This and all child exceptions will also provide a method to retrieve the HTTP status code which raised the exception. 

```
int getHttpStatusCode()
```

This exception will be raised if an unknown error is returned by the server. Known errors are represented by child exceptions described below.

#### ConflictException

The ConflictException extends the OsiamRequestException and will be thrown if any conflicts happened while processing the request on the server (HTTP status code 409).

#### ForbiddenException

The ForbiddenException extends the OsiamRequestException and will be thrown if you are not allowed to do the requested task (HTTP status code 403).

#### NoResultException

The NoResultException extends the OsiamRequestException and will be thrown if a User/Group which wants to be created or deleted do not exist (HTTP status code 404).

#### UnauthorizedException

The UnauthorizedException extends OsiamRequestException and will be thrown if you are not authorized to do the requested task (HTTP status code 401).


## Error messages and codes

The Osiam Exceptions will contain a Exception Id which will it make easy to recognize the individual exceptions. The id's will all start with "OSIAM-C-" followed by an individual number and ending with an ":".

### OSIAM-C-G?.??:

In case a error retrieved from the Osiam server or an other REST and SCIM conform server could not be deserialized a exception with an generic exception id will be thrown. This message will contain the status code of the http request and if possible the complete error body. 

### OSIAM-C-1001

Message: "OSIAM-C-1001: No endpoint to the OSIAM Authentification server has been set."

Reason: No general endpoint to an Osiam server and no specific endpoint to the Authentification server has been set in the OsiamConnector.Builder.

thrown Exception: org.osiam.client.exception.InvalidAttributeException

### OSIAM-C-1002

Message: "OSIAM-C-1002: No endpoint to the OSIAM Resource server has been set."

Reason: No general endpoint to an Osiam server and no specific endpoint to the Resource server has been set in the OsiamConnector.Builder.

thrown Exception: org.osiam.client.exception.InvalidAttributeException

### OSIAM-C-c

Message: "OSIAM-C-1101: Unable to perform Request to retrieve or to refresh a access token."

Reason: In case of a problem or the connection was aborted.

thrown Exception: org.osiam.client.exception.ConnectionInitializationException

### OSIAM-C-1102

Message: "OSIAM-C-1102: Unable to retrieve a refresh token without an existing access token."

Reason: You tried to retrieve a refresh token while giving non old access token.

thrown Exception: org.osiam.client.exception.ConnectionInitializationException

### OSIAM-C-1103

Message: "OSIAM-C-1103: Unable to Build Request in this encoding."

Reason: The system you are using doesn't support a UTF-8 encoding

thrown Exception: org.osiam.client.exception.ConnectionInitializationException
