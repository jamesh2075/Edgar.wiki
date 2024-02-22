This is a sample project for Fora Financial.
[Wiki / About the EDGAR App](https://dev.azure.com/bluevisionsoftware/1ed0d76b-936d-4c6d-95b7-486b914b99e4/_wiki/wikis/60a68e01-ec4b-4ae7-ad7f-08eaace498e8?pagePath=%2FAbout%20the%20EDGAR%20App)
The EDGAR App
This app consists of a front-end UI built with Angular. The back-end API uses [ASP.NET](http://asp.net/)  Core. The [ASP.NET](http://asp.net/)  Core Web API also includes a WebJob that can manually download data that is used by the API.

See a live version of the web site at [https://edgarclient.azurewebsites.net](https://dev.azure.com/bluevisionsoftware/EDGAR).

View the OpenAPI (Swagger) documentation at [https://edgarapi.azurewebsites.net/swagger](https://dev.azure.com/bluevisionsoftware/EDGAR).

To clone the code:

git clone https://github.com/jamesh2075/Edgar.git 

This project consists of two build pipelines and three release pipelines. One build pipeline builds the [ASP.NET](http://asp.net/)  Core API, MSTest Unit Tests, and the WebJob. The other build pipeline builds the Angular UI.

One release pipeline deploys the [ASP.NET](http://asp.net/)  Core API and WebJob to Azure. The second release pipeline deploys the Angular UI to Azure. These two pipelines run on a trigger that watches for build artifacts. The third pipeline runs on demand, and it deploys all apps.

The project was created to adhere to these requirements: [Fora Coding Challenge v1.1.pdf](https://dev.azure.com/bluevisionsoftware/1ed0d76b-936d-4c6d-95b7-486b914b99e4/_apis/git/repositories/60a68e01-ec4b-4ae7-ad7f-08eaace498e8/Items?path=/.attachments/Fora%20Coding%20Challenge%20v1.1-86074ee3-741b-4dd7-b26c-6e3d929c404a.pdf&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true)