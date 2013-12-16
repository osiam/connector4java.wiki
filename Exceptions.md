The OSIAM Connector4Java provides different own exceptions to provide a easy way to handle the different reasons of failure.

The exceptions are:

- [OsiamClientException](https://github.com/osiam/connector4java/wiki/Exceptions#osiamclientexception)
  - [InvalidAttributeException](https://github.com/osiam/connector4java/wiki/Exceptions#invalidattributeexception)
  - [ConnectionInitializationException](https://github.com/osiam/connector4java/wiki/Exceptions#connectioninitializationexception)
  - [OsiamRequestException] (https://github.com/osiam/connector4java/wiki/Exceptions#osiamrequestexception)
     - [ConflictException] (https://github.com/osiam/connector4java/wiki/Exceptions#conflictexception)
     - [ForbiddenException] (https://github.com/osiam/connector4java/wiki/Exceptions#forbiddenexception)
     - [NoResultException] (https://github.com/osiam/connector4java/wiki/Exceptions#noresultexception)
     - [UnauthorizedException] (https://github.com/osiam/connector4java/wiki/Exceptions#unauthorizedexception)

## OsiamClientException

The basic Exception is the OsiamClientException Exception which extends the RuntimeException

### InvalidAttributeException

The InvalidAttributeException extends the OsiamClientException and will be thrown if an invalid Argument has been given. For example a null AccessToken.

### ConnectionInitializationException

The ConnectionInitializationException extends the OsiamClientException and will be thrown if no connection to the OSIAM server can be created

### OsiamRequestException

The OsiamRequestException extends the OsiamClientException.

This is the basic Exception if the connection to the server is successful but something else got wrong.
This and all child exception will also provide an method to retrieve the HttpResponse code which raised the exception. 

```h
int getHttpStatusCode()
```

#### ConflictException

The ConflictException extends the OsiamRequestException and will be thrown if any conflicts happen while doing the request.

returned HttpResponse: HttpStatus.SC_CONFLICT (409)

#### ForbiddenException

The ForbiddenException extends the OsiamRequestException and will be thrown if you are not allowed to do the requested task.

returned HttpResponse: HttpStatus.SC_FORBIDDEN (403)

#### NoResultException

The NoResultException extends the OsiamRequestException and will be thrown if a User/Group which wants to be created or deleted do not exist.

returned HttpResponse: HttpStatus.SC_NOT_FOUND (404)

#### UnauthorizedException

The UnauthorizedException extends OsiamRequestException and will be thrown if you are not authorized to do the requested task.

returned HttpResponse: HttpStatus.SC_UNAUTHORIZED (401)