### **Prerequisites**

In order to use the ReferenceTokenExchange middleware there are a number of Identity Server prerequisites that must be in place.  As the middleware is designed to receive an inbound Reference Token in the call to the microservices gateway, which is then exchanged for a JWT for use in calls to downstream services, the prerequisites are as follows:

1) An Identity Server client for the application which will call the microservices gateway.  This client should be configured with an AccessTokenType of Reference within Identity Server.

2) An Identity Server resource for the microservices gateway API.

The configuration of the above Identity Server elements is covered by the quick starts of the Identity Server documentation, available [here](http://docs.identityserver.io/en/release/).

3) An Identity Server client for the microservices gateway API - it is the gateway client credentials which will be used to perform the exchange of the Reference Token for a JWT with Identity Server.

The Identity Server client that you setup for the microservices gateway must be setup with an Identity Server Extension Grant type, this ensures that the gateway has the correct permissions to perform the delegation when the ReferenceTokenExchange middleware is configured.

Information on Extension Grants within Identity Server is covered [here](http://docs.identityserver.io/en/release/topics/extension_grants.html) in the documentation.

Finally - there are assumed prerequisites of an actual client application which will call the microservices gateway, an API which is the microservices gateway and also downstream services that will be called by the microservices gateway, which require the JWT returned as part of the ReferenceTokenExchange for authorization. Other than detailing the configuration of ReferenceTokenExchange in the microservices gateway and how the JWT is made available for calls to downstream services, these applications will not be covered in this documentation.

### **Installing ReferenceTokenExchange**

The ReferenceTokenExchange middleware is available as a NuGet package, installing the middleware is as simple as adding the NuGet package Clawrenceks.Middleware.ReferenceTokenExchange to your project.

### **Configuring the ReferenceTokenExchange Middleware**

Once the relevant NuGet package has been added to your project it must be added into your ASP.NET Core pipeline, this is achieved by completing the steps below.

**Adding the ReferenceTokenExchange services**

The first step in configuring the ReferenceTokenExchange middleware is to add the relevant services to the ASP.NET Core Dependency Injection system. An Extension Method is provided to handle this, simply add the following to the ConfigureServices method within your project. The ReferenceTokenExchange configuration sits within the Clawrenceks.ReferenceTokenExchange.Configuration namespace, so a using statement should be added for this.

    services.AddReferenceTokenExchange();

**Configuring ReferenceTokenExchange**

Once the ReferenceTokenExchange middleware has been added to the dependency injection system it must then be added into the HTTP request pipeline.  The order in which the ReferenceTokenExchange middleware is added into the request pipeline is important, it must be added **_after_** the IdentityServerAuthentication middleware and **_before_** the ASP.NET Core MVC middleware.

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


The purpose of each of the properties set as part of the ReferenceTokenExchangeOptions is as follows:

**IdentityServerRootUrl** - This is the root URL of the Identity Server instance used to issue the Reference Token to your client application, which is also the instance that the microservices gateway will use to perform the Reference Token Exchange.

**DelegationTokenHeaderName** - Once the ReferenceTokenExchange has been performed the JWT will be added as a HTTP Header so that it can easily be read and used in the microservices gateway.  This property is used to set the name of the header that the JWT will be added to.

**ClientId** - The Client ID setup in Identity Server for the microservices gateway (see the [prerequisites](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/1-Installing-&-Configuring#prerequisites) at the beginning of this page)

**ClientSecret** - The Client Secret setup in Identity Server for the microservices gateway (see the [prerequisites](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/1-Installing-&-Configuring#prerequisites) at the beginning of this page)

**GrantType** - The name of the Extension Grant type configured in Identity Server for the microservices gateway (see the [prerequisites](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/1-Installing-&-Configuring#prerequisites) at the beginning of this page)

**Scope** - The scopes to be included in the JWT returned as part of the ReferenceTokenExchange operation.  These will be the scopes required by downstream microservices called by the microservices gateway.  Multiple scopes should be separated by a space, as per the example below.

    Scope = "scope1 scope2"

The steps above complete the basic configuration of the ReferenceTokenExchange middleware.  With this configuration in place any requests which hit the MVC controllers in your ASP.NET Core microservices gateway will have an additional HTTP header, named as per the value you configured for the DelegationTokenHeaderName property.  If ReferenceTokenExchange was successful this header will contain a JWT that can be used in an Authorization header when making calls to downstream microservices.

ReferenceTokenExchange is configured with informational logging, so if the JWT is blank in the HTTP headers please consult the logs for your HTTP request pipeline.

That completes the base configuration of the ReferenceTokenExchange middleware, it is however recommended that you configure caching so token exchange with identity server is not performed for every HTTP request. Details for adding caching can be found [here](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/2-Adding-Caching).
