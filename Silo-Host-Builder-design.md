
## What we want to do
Imitate ASP.NET Core's configuration and startup system, which is the evolution of very conscious improvements over several years. By standing on their shoulders we:
- Can provide an extremely flexible configuration sub-system
- Provide a configuration pattern that while new to Orleans, is familiar to the .NET ecosystem, and there is a lot of documentation around it
- Enable already-built 3rd party extensions (containers, loggers, declarative configuration binders, etc) without any or minimal Orleans awareness
- Avoid philosophical and extremely subjective wars about what is a better approach, we just rely on the results from the philosophical wars that already occurred while ASP.NET iterated on them
- There's an existing implementation we can take and update to our needs

In its simplest form, an Orleans silo should be configured in a few lines of code, but allow more extensive configuration tweaking via code, or explicitly pulling in bits of declarative configuration (from XML, json, cfcfg, etc) via the built-in Options mechanism in ASP.NET Core and most .NET Standard hostable libraries ([Microsoft.Extensions.Configuration](https://www.nuget.org/packages?q=Microsoft.Extensions.Configuration) and [Microsoft.Extensions.Options](https://www.nuget.org/packages?q=Microsoft.Extensions.Options) are nuget packages not tied to ASP.NET itself)

The intention is to stop using the existing `ClusterConfiguration` object that is geared mainly towards declarative configuration in XML, and hence constraint a lot of what we can achieve with static configuration, as opposed to modifying the services collection directly and leveraging DI for configuration and using strongly typed objects or references to other live services.

## ASP.NET Core introduction
These are some good resources to understand ASP.NET Core's approach, and will be extremely valuable to understanding the new design (especially the first 2 resources):
- [Application Startup](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup)
- [Configuration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration)
- [Hosting](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/hosting)
- [Replacing the default services container](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#replacing-the-default-services-container)

## Applying it to Orleans
The most important aspect of the new configuration system is the `Startup` class that must be defined by the end user. In its most basic form, the user will need to provide a `ConfigureServices` method that configure certain aspects of it, and also a `Configure` method that runs after the DI container is initialized but before the Silo starts.

```csharp
namespace MyOrleansHost
{
    public class Startup
    {
        public Startup(IHostingEnvironment env)
        {
            // Optionally set up a configuration that can bind values from several sources. 
            // Supports a ton of different configuration providers
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }

        public IConfigurationRoot Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container or configure Options.
        public void ConfigureServices(IServiceCollection services)
        {
            services.Configure<MessagingOptions>(options => options.ResponseTimeout = TimeSpan.FromSeconds(45));

            // Optionally specify default options so that individual providers can just fall back to using these values.
            // For example, if DataConnectionString is defined in those options, they will be automatically used by
            // the membership provider, storage providers, etc (unless explicitly overwritten when configuring them).
            services.ConfigureOrleansDefaultOptions(Configuration.GetSection("DefaultOptions"));

            services.AddAzureTableMembership();
        }

        public void Configure(ISiloBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            loggerFactory.AddConsole(Configuration.GetSection("Logging"));

            app.ConfigureStorageProviders(storageBuilder => storageBuilder.AddMemory("Default"));
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            var host = new SiloHostBuilder()
                .UseStartup<Startup>()
                .UseApplicationInsights()
                .Build();

            host.Run();
        }
    }
}
```

There is a lot of flexibility that the `Startup` class provides, such as using the environment name to optionally call different methods when configuring the services, or doing method injection on the Configure method. You can read more of these conventions in [Application Startup](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup).

Some aspects worth highlighting for people not familiar with this approach in ASP.NET:
- There's extension methods that light up only when the relevant package is referenced. For example `AddAzureTableMembership` would only appear when referencing the Azure integration package for Orleans.
- Each service implementation (including named providers) can be configured using strongly typed options that are relevant to it, and they will passed to it when activating the service implementation. There is no longer a need to have an `Initialize` method that gets invoked in the implementation with a configuration object that is essentially a string property bag.
- Data options can be specified either programmatically or coming from external declarative configuration, and the developer is in full control where they come from and the fallbacks. He can also leverage the increasing number of configuration providers (JSON, XML, Environment variables, Ini files, cscfg, databases, blobs, etc) and there is built-in support for dynamic reconfiguration (which each service implementation might decide to honor or not). Logging is an example that leverages dynamic reconfiguration out-of-the-box.
- Configuring a service (or provider) does no longer rely on just static *data* that needs to be serializable. A service can be injected with live dependencies, so you could share services, serializers, etc, and are feed into the services configuration in the same place as any other part of the system is configured (the `ConfigureServices` method). This opens up the door for huge opportunities.

## Named services (providers)
Where possible, we would attempt to align to the configuration approach used in ASP.NET Core, EntityFramework Core and existing library implementations that follow this model. There are a few cases where we have some existing features that deviate a little from their usage, such as configuring named services (providers) that could potentially even be of the same type (ie: there might be two Azure Blob Storage providers configured with different settings). Most of ASP.NET deals with configuring THE single service that implement a certain service interface. For these, I have a proposal that looks like the following:

```csharp
public class Startup
{
    // other aspects of the startup class excluded for brevity
    
    public void Configure(ISiloBuilder app)
    {
        app.ConfigureStorageProviders(storageBuilder =>
        {
            storageBuilder.AddMemory("Default");

            // can use default options (similar to how it works in the published release with SystemStore, by leverage configured default options).
            storageBuilder.AddAzureBlob("AzureBlobUsingDefaults");

            storageBuilder.AddAzureBlob("AzureBlobUsingExternal", Configuration.GetSection("StorageProviders:AzureBlob1"));

            storageBuilder.AddAzureBlob("AzureBlobOverriding", optionsBuilder =>
                optionsBuilder
                    .Configure(Configuration.GetSection("StorageProviders:AzureBlob1"))
                    .Configure(options => options.ContainerName = "overriden AzureBlob2")
                    .UseJson());
        });

        app.ConfigureStreamProviders(streamBuilder =>
        {
            streamBuilder.AddEventHub("EventHub", optionsBuilder =>
                optionsBuilder.Configure(options =>
                    {
                        options.CacheSizeMb = 100;
                        options.CheckpointerOptions.ConnectionString = Configuration.GetConnectionString("EventHub");
                        options.CheckpointerOptions.TableName = "mycheckpoints";
                    }));

            streamBuilder.AddEventHub("EventHubConfig1", optionsBuilder => optionsBuilder.Configure(Configuration.GetSection("StreamProviders:EventHubConfig1")));

            storageBuilder.AddSms("Sms");
        });
    }
}
```

There's a few aspects worth highlighting since there is no precedent in ASP.NET Core for named services configuration:
- These named providers are configured after DI was already set up (in the `Configure` method as opposed to `ConfigureServices`) as these do not configure the container itself, but add new provider instances to a certain provider manager.
- When configuring each provider, a similar approach to ASP.NET configuration is taken, where users can use the `.Configure` extension methods that can take either declarative configuration or a delegate to tweak configuration. Nevertheless these options are not globally accessible from the container, and instead are provided only to the named services being built. In contrast, calling `services.Configure<AzureBlobStorageOptions>(options => options.ContainerName = "MyApp")` on the service collection itself as is typical in ASP.NET would mean that `IOptions<AzureBlobStorageOptions>` can be injected in any object from DI and would get the configured options. As it's obvious by now, if we did that it would mean that developers wouldn't be able to provide 2 distinct options when configuring 2 different Azure Blob storage providers.

## Logging abstractions
As proposed in [Issue #2814: Use Microsoft.Extensions.Logging for logging abstractions](https://github.com/dotnet/orleans/issues/2814), we want to leverage this abstraction that is used mainly by ASP.NET Core (but others are picking it up too) so that we get out of the logging abstractions business. Using the existing `LogManager` that we currently have would require a few changes to make it non-static and also make it DI friendly for allowing different consumers that leverage the more flexible configuration system. Doing those upgrades would probably be costly, and also not align with our vision of externalizing what makes sense. Also, leveraging the Microsoft.Extensions.Logging abstraction means that every 3rd party integration built for it by users of ASP.NET will automatically work with Orleans. We can still provide a small adapter to hook up existing custom `ILogConsumer` implementations to it, to provide some easier backwards compatibility support. Design of this migration is outside of the scope of the Silo Builder, nevertheless it's a prerequisite to make the system as flexible as it intends.

## Hosting
There will be different ways to integrate with different hosts. For example, the whole `AzureSilo` façade that we have to integrate with Azure Cloud Services can be replaced with an extension method that hooks up to the Azure Configuration and environmental events for when the role is requesting to shut down, etc.

A (hand-wavy) example of how this could work is by doing:
```csharp
public class WorkerRole : RoleEntryPoint
{
    public override void Run()
    {
        var host = new SiloHostBuilder()
            .UseStartup<Startup>()
            .UseCloudServices() // this would configure ports, deployment ID, connection string from cscfg
            .Build();

        host.RunInCloudServices(); // will subscribe to environmental events and shut-down gracefully
    }
}
```

## Provider implementation example
```csharp
public class AzureBlobStorageProvider : IStorageProvider
{
    private string name;
    private AzureBlobStorageOptions options;

    public AzureBlobStorageProvider(string name, IOptions<AzureBlobStorageOptions> optionsAccessor, ISomeInjectedService injectedService)
    {
        this.name = name;
        this.options = optionsAccessor.Value;
    }

    public Task Start() { ... }

    public Task Stop() { ... }

    public override string ToString()
    {
        // Since there will not be a declarative XML config, have providers themselve provide a friendly string that can be used for troubleshooting and outputting to the log
        return $"{this.GetType().Name}: {this.name} - {this.options.ConnectionString}";
    }
}

public class AzureBlobStorageOptions : IConfigureSerializer
{
    public string ConnectionString { get; set; }
    public string ContainerName { get; set; }
    public IExternalSerializer Serializer { get; set; }
}
```

Notice the lack of the `Init` method (which in the current version receives the configuration property bag and a runtime to be able to resolve services (service location as opposed to dependency injection). The current approach also requires a parameterless constructor, whilst in the proposed version the provider is injected with its name, strongly typed options specific to that named provider, and any number of services coming from the container.
Each provider is free to store the `IOptions<TOptions>` and subscribe to changes if that is appropriate, otherwise they can just access and read the options at activation time, which will likely be how we do our first migration to the new system, since it's how it works today.

## Unit testing
Since we are getting rid of the serializable `ClusterConfiguration`, in order to set up the test cluster, developers will be encouraged to use a custom Startup type to configure it. The `TestCluster` infrastructure will support passing declarative settings to all silos in the cluster by leveraging the Configuration subsystem, so not all the configuration need to be statically determined by each silo individually.

## Legacy support of ClusterConfiguration
Even though the old `ClusterConfiguration` will no longer be used internally, we will initially provide a way to re-use this legacy class and map that declarative data to the new configuration system, since the new approach is more flexible. This is to ease the migration process for existing users. Nevertheless, we'll mark this approach as obsolete and eventually get rid of it. That means that users that do not care about the more flexible configuration could just do:
```csharp
public static void Main(string[] args)
{
    var clusterConfiguration = new ClusterConfiguration();
    // call clusterConfiguration.Load("OrleansConfiguration.xml") or configure programmatically
    var host = new SiloHostBuilder()
        .UseLegacyConfiguration(clusterConfiguration)
        .Build();

    host.Run();
}
```
There is no need to specify a Startup type when using this approach.

For custom extensions (such as custom Storage or Stream provider implementations), we'll defer the decision of whether will require changes to the implementation to align with the new approach, or whether we can provide a bridge so that the existing implementations are source code compatible and can be recompiled without any changes. Which option we choose will be based both on feedback from the community and the shape that this Builder approach takes.

## Changes to stream providers dynamic reconfiguration
Short version: we'll still allow adding and removing stream providers dynamically at the silo-level, but not automatically propagate the changes to the entire cluster. Each silo should implement this at the application level (ie: by all polling an external store with this information and reacting similarly).
Long version: This is a niche feature that we added not so long ago, but since there will be changes to it, I wanted to make them explicit. Currently there is a way to use the ManagementGrain to add new stream providers after the cluster started (or remove existing ones). This call receives an updated `ProviderCategoryConfiguration` (part of the legacy configuration oject) with the new stream providers included, and it serializes it and sends it to all the silos in the cluster. They would then deserialize it and add or remove the new/removed providers in the list (but wouldn't update if there's changes in the existing running providers).
Since this is a strange feature that can have unforseen consequences if a particular silo misses an update (because it was restarted, etc) and requires app-level code to have configurations in sync, we are considering dropping the feature. We will still provide an API to add or remove stream providers at runtime, but this can be done at the silo level, not at the cluster level. That means that all silos in a cluster should be polling for a certain external config change that would trigger addition or removal of a stream providers if their domain requires so. This removes the constraint that the entire configuration for each stream provider implementation must be serializable, which we are moving away from with the builder approach.

## Working prototype
For the curious, I created a prototype that runs (although doesn't really hosts Orleans, just validates that configuration flows correctly to the right providers, and that the extension methods that take delegates are indeed achievable and not just hand-waving a design).
The prototype references the [Microsoft.AspNetCore.Hosting](https://www.nuget.org/packages/Microsoft.AspNetCore.Hosting/) package to avoid copying a few of the hosting classes, but in the real implementation we intend not to do so to avoid confusion with namespaces and other non-Orleans related hosting abstractions, and just copy from their sources and adapt them. Ideally at some point we can converge if they provide a hosting abstraction not so tightly coupled to ASP.NET, as is being discussed [here](https://github.com/aspnet/Hosting/issues/889).

The prototype is in [jdom/Orleans.Hosting](https://github.com/jdom/Orleans.Hosting/tree/master/MyOrleansHost).