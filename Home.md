using Microsoft.Extensions.Configuration;
using Polly;
using System.Net.Http;
using System.Threading.Tasks;

namespace MyFunctionApp
{
    public class MyHttpService : IMyHttpService
    {
        private readonly HttpClient _httpClient;
        private readonly IConfiguration _configuration;

        public MyHttpService(HttpClient httpClient, IConfiguration configuration)
        {
            _httpClient = httpClient;
            _configuration = configuration;
        }

        public async Task<string> GetDataAsync(string endpoint)
        {
            // Get initial key from config if not set in context
            var apiKeys = _configuration.GetSection("HttpSettings:ApiKeys").Get<string[]>() ?? new[] { "keya" };
            string apiKey = Context.TryGetValue(PolicyContextItems.ContextKey, out var context) && context.TryGetValue("ApiKey", out var key) ? key.ToString() : apiKeys[0];

            var request = new HttpRequestMessage(HttpMethod.Get, endpoint);
            request.Headers.Add("Authorization", $"Bearer {apiKey}");

            HttpResponseMessage response = await _httpClient.SendAsync(request);
            response.EnsureSuccessStatusCode(); // Throws on non-2xx
            return await response.Content.ReadAsStringAsync();
        }
    }
}