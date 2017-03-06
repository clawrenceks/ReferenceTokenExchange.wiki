### **Prerequisites**

In order to use the ReferenceTokenExchange middleware there are a number of Identity Server prerequisites that must be in place.  As the middleware is designed to receive an inbound Reference Token in the call to the microservices gateway, which is then exchanged for a JWT for use in calls to downstream services, the prerequisites are as follows:

1) An Identity Server client for the application which will call the microservices gateway.  This client should be configured with an AccessTokenType of Reference within Identity Server.

2) An Identity Server resource for the microservices gateway API.

The configuration of the above Identity Server elements is covered by the quickstarts of the Identity Server documentation, available [here](http://docs.identityserver.io/en/release/).

3) An Identity Server client for the microservice gateway API - it is the gateway client credentials which will be used to perform the exchange of the Reference Token for a JWT with Identity Server.

The Identity Server client that you setup for the microservices gateway must be setup with an Identity Server Extension Grant type, this ensures that the gateway has the correct permissions to perform the delegation when the ReferenceTokenExchange middleware is configured.

Information on Extension Grants within Identity Server is covered [here](http://docs.identityserver.io/en/release/) in the documentation.

Finally - there are assumed prerequisites of an actual client application which will call the microservices gateway, an API which is the microservices gateway and also downstream services that will be called by the microservices gateway, which require the JWT returned as part of the ReferenceTokenExchange to be present. Other than detailing the configuration of ReferenceTokenExchange in the microservices gateway and how the JWT is made available for calls to downstream services, these applications will not be covered in this documentation.

### **Installing ReferenceTokenExchange**

Content here will describe adding the NuGet package.

### **Configuring the ReferenceTokenExchange Middleware**

Content here will describe configuring the ReferenceTokenExchange middleware.