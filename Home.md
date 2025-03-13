using Microsoft.Extensions.Configuration;
using Polly;
using Polly.Extensions.Http;
using System;
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

namespace MyFunctionApp
{
    public class HttpPolicyHandler : DelegatingHandler
    {
        private readonly IConfiguration _configuration;

        public HttpPolicyHandler(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            var apiKeys = _configuration.GetSection("HttpSettings:ApiKeys").Get<List<string>>() ?? new List<string> { "keya" };
            TimeSpan overallTimeout = TimeSpan.TryParse(_configuration["HttpSettings:OverallTimeout"], out var timeout) ? timeout : TimeSpan.FromSeconds(10);

            int keyIndex = -1;
            var context = new Context();

            var retryPolicy = HttpPolicyExtensions
                .HandleResult<HttpResponseMessage>(msg => msg.StatusCode == HttpStatusCode.TooManyRequests)
                .RetryAsync(apiKeys.Count * 2,
                    onRetry: (result, retryCount, ctx) =>
                    {
                        keyIndex = (keyIndex + 1) % apiKeys.Count;
                        ctx["ApiKey"] = apiKeys[keyIndex];
                        request.Headers.Remove("Authorization");
                        request.Headers.Add("Authorization", $"Bearer {apiKeys[keyIndex]}");
                        return retryCount % apiKeys.Count == 0 ? TimeSpan.FromSeconds(1) : TimeSpan.Zero;
                    });

            var timeoutPolicy = Policy.TimeoutAsync<HttpResponseMessage>(overallTimeout);

            var policy = Policy.WrapAsync(timeoutPolicy, retryPolicy);

            return await policy.ExecuteAsync(ctx => base.SendAsync(request, cancellationToken), context);
        }
    }
}