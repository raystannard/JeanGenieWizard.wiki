using Microsoft.Azure.Functions.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using System.Net.Http;

[assembly: FunctionsStartup(typeof(MyFunctionApp.Startup))]

namespace MyFunctionApp
{
    public class Startup : FunctionsStartup
    {
        public override void Configure(IFunctionsHostBuilder builder)
        {
            builder.Services.AddSingleton<HttpPolicyFactory>();
            builder.Services.AddHttpClient<IMyHttpService, MyHttpService>(client =>
            {
                var config = builder.GetContext().Configuration;
                client.BaseAddress = new Uri(config["HttpSettings:BaseUrl"]);
            })
            .AddPolicyHandler((serviceProvider, request) =>
            {
                var policyFactory = serviceProvider.GetRequiredService<HttpPolicyFactory>();
                return policyFactory.GetRetryWithTimeoutPolicy();
            });

            builder.Services.AddScoped<IMyHttpService, MyHttpService>();
        }
    }
}