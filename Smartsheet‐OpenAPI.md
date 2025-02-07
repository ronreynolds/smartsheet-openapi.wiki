# Overview
the purpose of this project is to make it possible to generate code in any reasonable programming language that can be used to call the Smartsheet API.  ideally the generated code will support all (or at least the vast majority of) use-cases supported by the various language-specific SDKs currently maintained by Smartsheet Engineering members and the public (and those of us who used to be in Smartsheet Engineering). :grin: 

* [API Docs (and an OpenAPI spec that is totally broken)](https://smartsheet.redoc.ly/)
  * i'm almost certain the OpenAPI spec was written to generate the documentation; it was never intended to be used to generate code :-1: 
* [Python-SDK](https://github.com/smartsheet/smartsheet-python-sdk)
* [C# SDK](https://github.com/smartsheet/smartsheet-csharp-sdk)
* [JavaScript SDK](https://github.com/smartsheet/smartsheet-javascript-sdk)
* [Java SDK](https://github.com/smartsheet/smartsheet-java-sdk) :partying_face: 

# Progress to date
so far this project has:
* refactored the OpenAPI spec sufficiently to parse and process it into Java code
* basic testing of the simplest Apis (`ServerInfo` and `Users`) to verify they work for reading server and user information
* determined that the SheetsApi doesn't work yet
  * issues with processing the JSON in the response, presumably because the endpoint claims it can return multiple MIME types ("application/json", "application/pdf", "application/vnd.ms-excel", "text/csv")
  * most likely these will need to be teased apart into different endpoints so that the client can know, a priori, what the response will at least basically look like.
