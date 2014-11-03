This snippet shows how to create a GitHub release using the REST API.

First go to your GitHub account and create a personal access token, then use it as the username in the code below.

```csharp
namespace GithubReleaseCreator
{
    class Program
    {
        static void Main(string[] args)
        {

            string username = "[Your personal access token here]";
            string password = "x-oauth-basic";
            string repoOwner = "dazinator"; // the username of the repo owner
            string repoName = "crmado"; // the repo name
            string tagName = "1.2.7+5"; // a tag that already exists against the repo.
            string releaseName = string.Format("{0} v{1}", repoName, tagName); // A name to be given to release.
            string description = "Description of the release";
            bool draft = true; // Whether it is a draft release.
            bool prerelease = false; // Whether its a pre-release.


            var client = new RestClient("https://api.github.com");

            var request = new RestRequest(Method.POST);
            string resource = string.Format("/repos/{0}/{1}/releases", repoOwner, repoName);
            request.Resource = resource;
            request.RequestFormat = DataFormat.Json;
           
            string releaseJson = string.Format(@"""tag_name"": ""{0}"", ""target_commitish"": ""master"", ""name"": ""{1}"", ""body"": ""{2}"", ""draft"": {3}, ""prerelease"": {4}", tagName, releaseName, description, draft.ToString().ToLowerInvariant(), prerelease.ToString().ToLowerInvariant());
            releaseJson = "{" + releaseJson + "}";       

            request.AddHeader("Accept", "application/vnd.github.v3+json");
            request.Credentials = new System.Net.NetworkCredential(username, password);

            var authHeader = string.Format(CultureInfo.InvariantCulture, "Basic {0}", Convert.ToBase64String(Encoding.UTF8.GetBytes(string.Format(CultureInfo.InvariantCulture, "{0}:{1}", username, password))));
            request.AddHeader("Authorization", authHeader);
          
            request.AddParameter("application/json; charset=utf-8", releaseJson, ParameterType.RequestBody);
         
            var response = client.Execute(request);
            Console.WriteLine(response.Content);

        }

    }
}
```