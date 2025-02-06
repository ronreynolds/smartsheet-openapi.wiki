the purpose of this wiki is to document the basic use patterns of the OpenAPI-generated Java code.

# `ApiClient`
the core of the framework is an instance of `ApiClient` which wraps the selected HTTP client, JSON-processor, etc.  
the vanilla `ApiClient` (which can be created via the ctor or via `Configuration.getDefaultApiClient()`) isn't terribly useful for APIs that require common headers or do any other modification of the HTTP client behavior.  you can, technically, pass the auth header with every API call but i'm not sure why you'd want to.

## `ApiClients`
this simple factory class gathers up various common settings from the environment variables or system properties and adds them to lambdas that modify the HTTP request and, optionally, log the HTTP response objects.  many HTTP client libraries offer this as well; this just seemed simpler (and has only really been tested with the JDK native `java.net.http.*` classes so far.  this class also contains an enum of available Smartsheet API endpoints and some thread-safe ways in which to store and modify the client (any time a setting is changed the next call to `getDefaultClient()` will return a client with those new settings (i.e., for the most part it doesn't modify existing `ApiClient` behavior other than request/response logging which can be enabled/disabled at any time for all `ApiClient` objects returned by `ApiClients.getDefaultClient()`).

# <Area>Api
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
* `ServerInfoApi`
* `SharingApi`
* `SheetsApi`
* `SheetSummaryApi`
* `TemplatesApi`
* `TokenApi`
* `UpdateRequestsApi`
* `UsersApi`
* `WebhooksApi`
* `WorkspacesApi`