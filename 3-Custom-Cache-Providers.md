### **Implementing a Custom Cache Provider**

Caching in the ReferenceTokenExchange middleware is extensible and allows developers to provide their own caching implementation. A custom cache provider is an implementation of the ITokenExchangeCache interface, located in the Clawrenceks.ReferenceTokenExchange.Caching namespace.  Once a custom cache provider has been created this can be registered using a generic version of the AddCaching Extension Method shown in the [adding caching](https://github.com/clawrenceks/ReferenceTokenExchange/wiki/2-Adding-Caching) section of this wiki.

Using the generic AddCaching Extension Method requires that an ITokenExchange implementation be passed as the generic type and that a service lifetime be passed into the constructor.  The service lifetime represents the lifetime for the cache provider within the dependency injection framework, more information on service lifetimes within the ASP.NET Core dependency injection system can be found under the Service Lifetimes and Registration Options heading [in this Microsoft documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection).

The code example below demonstrates registering a custom cache implemented by the type CustomCacheProvider - in this instance the custom cache is registered with a transient lifetime in the dependency injection container.

        public void ConfigureServices(IServiceCollection services)
        {
            services.AddMvc();
            services.AddReferenceTokenExchange()
                .AddCaching<CustomCacheProvider>(ServiceLifetime.Transient);
        }

This completes the registration of a custom cache provider.