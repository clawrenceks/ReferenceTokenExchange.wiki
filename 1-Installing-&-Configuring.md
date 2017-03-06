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

The ReferenceTokenExchange middleware is available as a NuGet package, installing the middleware is as simple as adding the NuGet package Clawrenceks.Middleware.ReferenceTokenExchange to your project.

### **Configuring the ReferenceTokenExchange Middleware**

On the relevant NuGet package has been added to your project it must be added into your ASP.NET Core pipeline, this is achieved by completing the steps below.

**Adding the ReferenceTokenExchange services**

The first step in configuring the ReferenceTokenExchange middleware is to add the relevant services to the ASP.NET Core Dependency Injection system. An Extension Method is provided to handle this, simply add the following to the ConfigureServices method within your project. The ReferenceTokenExchange configuration sits within the Clawrenceks.ReferenceTokenExchange.Configuration namespace, so a using statement should be added for this.

    services.AddReferenceTokenExchange();

**Configuring ReferenceTokenExchange**

Once the ReferenceTokenExchange middleware has been added to the dependency injection system it must then be added into the HTTP request pipeline.  The order in which the ReferenceTokenExchange middleware is added into the request pipeline is important, it must be added **_after_** the IdentityServerAuthentication middleware and **_before_** the ASP.NET Core MVC middleware

An Extension Method named UseReferenceTokenExchange is made available to add ReferenceTokenExchange into the HTTP request pipeline, this Extension Method requires a ReferenceTokenExchangeOptions object to be passed in as part of the configuration.  An example HTTP request pipeline including the ReferenceTokenExchange middleware can be seen below, the intended values for each of the ReferenceTokenExchangeOptions properties are detailed beneath the code snippet.

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        loggerFactory.AddConsole();

        app.UseIdentityServerAuthentication(options);

        app.UseReferenceTokenExchange(new ReferenceTokenExchangeOptions
        {
            IdentityServerRootUrl = "https://localhost:5000",
            DelegationTokenHeaderName = "DelegationToken",
            ClientId = "apigateway",
            ClientSecret = "secret",
            GrantType = "delegation",
            Scope = "ExampleScope"
        });

        app.UseMvc();
    }


fhjksdhfjskdfhjksdfs



