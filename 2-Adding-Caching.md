### **Caching for ReferenceTokenExchange**

After completing the [installation and configuration](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/1-Installing-%26-Configuring) of ReferenceTokenExchange one of the first things that you will want to do is enable caching. ReferenceTokenExchange includes in memory caching and also allows for the implementation of a custom cache.

Without caching enabled every request that is processed by the ReferenceTokenExchange middleware will make calls into Identity Server to perform the exchange of the inbound Reference Token for a JWT to be used in calls to downstream microservices.  

When caching is enabled the ReferenceTokenExchange middleware will first check the cache for a JWT linked to the inbound Reference Token - if a JWT is present this will be added into the HTTP header so that it is available for use in calls to downstream microservices.  If a JWT is not located in the cache the ReferenceTokenExchange middleware will request the JWT from the Identity Server and add this into the cache so that it is available for future requests - this improves the performance of future requests.

### **Enabling In Memory Caching**

In Memory Caching for ReferenceTokenExchange is enabled using the AddInMemoryCache Extension Method for the ReferenceTokenExchange services registered inside of the ConfigureServices method of your project.  An example which uses the Extension Method to add caching can be seen below.

        public void ConfigureServices(IServiceCollection services)
        {
            services.AddMvc();
            services.AddReferenceTokenExchange()
                .AddInMemoryCache();
        }
 
Once caching is enabled the first request into the microservices gateway for a given Reference Token will perform an online operation with the Identity Server instance, adding the JWT returned into the in memory cache.  Subsequent requests will be satisfied by the cache.  The ReferenceTokenExchange middleware logs generated as part of the HTTP request pipeline will indicate when a request is satisfied by the cache, or when a request is satisfied by a call into Identity Server.

### **Token Expiry**

JWTs have a lifetime associated with them and JWTs in the cache will eventually expire and become invalid.  The ReferenceTokenExchange middleware handles token expiry and before a JWT is returned from the cache a check is performed to ensure that the token has not expired.  If a JWT has expired the RefererenceTokenExchange middleware will remove the token from the cache and will make a call into the Identity Server instance to perform an online token exchange.  When a new JWT is returned this will be added into the cache for use as part of future requests.

Token expiry time is controlled by the access token lifetime configured for the microservices gateway client within Identity Server. To increase the length of time that a token will remain valid for in the ReferenceTokenExchange cache the access token lifetime should be increased accordingly within the Identity Server configuration.

### **Custom Cache Providers**

The ReferenceTokenExchange middleware also allows for a custom cache implementation to be provided for users who want to implement their own token cache. Steps for configuring a custom cache provider are documented in the [custom cache providers](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/3-Custom-Cache-Providers) section of this wiki. 