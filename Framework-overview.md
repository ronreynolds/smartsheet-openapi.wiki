the purpose of this wiki is to document the OpenAPI-generated Java code and a few extensions to hopefully make using it a bit easier.

# `ApiClient`
the core of the framework is an instance of `ApiClient` which wraps the selected HTTP client, JSON-processor, etc.  
the vanilla `ApiClient` (which can be created via the ctor or via `Configuration.getDefaultApiClient()`) isn't terribly useful for APIs that require common headers or do any other modification of the HTTP client behavior.  you can, technically, pass the auth header with every API call but i'm not sure why you'd want to.

## `ApiClients`
this simple factory class gathers up various common settings from the environment variables or system properties and adds them to lambdas that modify the HTTP request and, optionally, log the HTTP response objects.  many HTTP client libraries offer this as well; this just seemed simpler (and has only really been tested with the JDK native `java.net.http.*` classes so far.  this class also contains an enum of available Smartsheet API endpoints and some thread-safe ways in which to store and modify the client (any time a setting is changed the next call to `getDefaultClient()` will return a client with those new settings (i.e., for the most part it doesn't modify existing `ApiClient` behavior other than request/response logging which can be enabled/disabled at any time for all `ApiClient` objects returned by `ApiClients.getDefaultClient()`).

## Settings
to configure the client `ApiClients` tries to support much of the same behavior as the [smartsheet-java-sdk](https://github.com/smartsheet/smartsheet-java-sdk).  one minor difference is that this frameworks supports System props as well as Environment vars.
* `SMARTSHEET_ACCESS_TOKEN` = <token> to authenticate the requests to the Smartsheet API server
* `LOG_REQUEST` = true to enable logging of the request before it's sent to the server
* `LOG_RESPONSE` = true to enable logging of the response received from the server before it's processed into a model

## Other similarities to Smartsheet Java-SDK
* User-Agent header contains library, JDK, and OS info
* support for "Assume-User" and "Smartsheet-Change-Agent" HTTP headers

## Differences from Smartsheet Java-SDK
* doesn't force "Content-Type" request header to "application/json"
  * this made sense because some API endpoints state they accept content types other than just JSON
* supports more endpoints
  * still working thru this one tho most of it, i believe, are issues with the OpenAPI spec itself and bugs in the code-generator

# `*Api`
in order to use a set of endpoints defined by the OpenAPI spec code creates an immutable instance of a functional-area's `Api` class.  currently there are 31 such classes:
* `AlternateEmailAddressApi`
* `AttachmentsApi`
* `AutomationRulesApi`
* `CellImagesApi`
* `CellsApi`
* `ColumnsApi`
* `CommentsApi`
* `ContactsApi`
* `CrossSheetReferencesApi`
* `DashboardsApi`
* `DiscussionsApi`
* `EventsApi`
* `FavoritesApi`
* `FoldersApi`
* `GroupMembersApi`
* `GroupsApi`
* `HomeApi`
* `ImportApi`
* `ProofsApi`
* `ReportsApi`
* `RowsApi`
* `SearchApi`
* `ServerInfoApi` :white_check_mark:
* `SharingApi`
* `SheetsApi`
* `SheetSummaryApi`
* `TemplatesApi`
* `TokenApi`
* `UpdateRequestsApi`
* `UsersApi`
* `WebhooksApi`
* `WorkspacesApi`