using Microsoft.Extensions.Configuration;
using Polly;
using Polly.Extensions.Http;
using System;
using System.Net.Http;

namespace MyFunctionApp
{
    public class HttpPolicyFactory
    {
        private readonly IConfiguration _configuration;

        public HttpPolicyFactory(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        public IAsyncPolicy<HttpResponseMessage> GetTimeoutPolicy()
        {
            // Read timeout as a TimeSpan from config, default to 10 seconds if invalid
            string timeoutString = _configuration["HttpSettings:Timeout"];
            TimeSpan timeout = TimeSpan.FromSeconds(10); // Default fallback

            if (!string.IsNullOrEmpty(timeoutString))
            {
                if (TimeSpan.TryParse(timeoutString, out TimeSpan parsedTimeout))
                {
                    timeout = parsedTimeout;
                }
            }

            // Ensure a minimum sensible value
            if (timeout <= TimeSpan.Zero)
            {
                timeout = TimeSpan.FromSeconds(10); // Fallback to default
            }

            // Define timeout policy with TimeSpan
            return HttpPolicyExtensions
                .HandleTransientHttpError() // Handles 5xx, 408, etc.
                .Or<TimeoutRejectedException>() // Include timeout failures
                .TimeoutAsync(timeout);
        }
    }
}