using System;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
using Polly;
using Polly.Retry;
using System.Net;
using System.Collections.Generic;
using System.Threading;
using Polly.Timeout;

namespace YourNamespace
{
    public class RestServiceCaller
    {
        private readonly HttpClient _httpClient;
        private readonly ILogger _logger;
        private readonly List<string> _apiKeys;
        private int _currentKeyIndex;

        public RestServiceCaller(IHttpClientFactory httpClientFactory, ILogger<RestServiceCaller> logger)
        {
            _httpClient = httpClientFactory.CreateClient();
            _logger = logger;
            _apiKeys = new List<string> { "keya", "keyb", "keyc" };
            _currentKeyIndex = 0;
        }

        [FunctionName("CallRestService")]
        public async Task Run(
            [TimerTrigger("0 */5 * * * *")] TimerInfo myTimer,
            ILogger log)
        {
            // Define overall timeout policy (10 seconds)
            var timeoutPolicy = Policy.TimeoutAsync<HttpResponseMessage>(
                TimeSpan.FromSeconds(10),
                TimeoutStrategy.Optimistic,
                onTimeoutAsync: async (context, timespan, task) =>
                {
                    _logger.LogWarning($"Overall operation timed out after {timespan.TotalSeconds} seconds");
                    await Task.CompletedTask;
                });

            // Define retry policy for 429 responses
            AsyncRetryPolicy<HttpResponseMessage> retryPolicy = Policy
                .HandleResult<HttpResponseMessage>(r => r.StatusCode == HttpStatusCode.TooManyRequests)
                .WaitAndRetryAsync(
                    retryCount: int.MaxValue, // Retry indefinitely within timeout
                    sleepDurationProvider: (retryCount) =>
                    {
                        // Wait only after trying all keys once
                        return retryCount % _apiKeys.Count == 0 ? TimeSpan.FromSeconds(1) : TimeSpan.Zero;
                    },
                    onRetryAsync: async (response, timespan, retryCount, context) =>
                    {
                        SwitchToNextKey();
                        _logger.LogWarning($"Received 429. Switched to key index {_currentKeyIndex}. Retry attempt {retryCount}. Waiting {timespan.TotalSeconds} seconds.");
                        await Task.CompletedTask;
                    });

            // Combine policies: timeout wraps retry
            var combinedPolicy = timeoutPolicy.WrapAsync(retryPolicy);

            try
            {
                var cts = new CancellationTokenSource();
                var response = await combinedPolicy.ExecuteAsync(
                    async ct =>
                    {
                        var request = new HttpRequestMessage(HttpMethod.Get, "https://your-api-endpoint.com");
                        request.Headers.Add("Authorization", $"Bearer {_apiKeys[_currentKeyIndex]}");

                        _logger.LogInformation($"Attempting request with key: {_apiKeys[_currentKeyIndex].Substring(0, 4)}...");

                        var result = await _httpClient.SendAsync(request, ct);
                        return result;
                    },
                    cts.Token);

                if (response.IsSuccessStatusCode)
                {
                    string content = await response.Content.ReadAsStringAsync();
                    _logger.LogInformation($"Success! Response: {content}");
                }
                else
                {
                    _logger.LogError($"Failed with status code: {response.StatusCode}");
                }
            }
            catch (TimeoutRejectedException)
            {
                _logger.LogError("Operation exceeded 10-second timeout");
                throw;
            }
            catch (Exception ex)
            {
                _logger.LogError($"Unexpected error: {ex.Message}");
                throw;
            }
        }

        private void SwitchToNextKey()
        {
            _currentKeyIndex = (_currentKeyIndex + 1) % _apiKeys.Count;
        }
    }
}