Welcome to the smartsheet-openapi wiki!
(please excuse the mess; very much a WIP)

# Basic Usage
## Boilerplate code
```java
//      ApiClients.setServer(ApiClients.Server.EU); - to change the base URL used to reach Smartsheet
//      ApiClients.setAuthToken("someAuthToken"); - to change the auth-token from the default pulled from env
//      ApiClients.setAssumedUser("assumedUserName"); - to perform actions on behalf of another user?  (admin power?)
//      ApiClients.setChangeAgent("changeAgent"); - to send a custom "change-agent" header?  (possibly related to assumed-user?)
// ... various other rarely-if-ever used settings...

        ApiClient client = ApiClients.getDefaultClient();
```
the `ApiClient` object wraps the low-level request/response processing (header injection, optional logging, handling of HTTP plumbing, etc).  it is then passed to an instance of a `<Area>Api` which contains the methods of that functional area.  the `<Area>Api` instances are stateless and thus thread-safe.  a more common way to get the default `ApiClient` is via `Configuration.getDefaultApiClient()` however this class is minimal and not sufficient for the customization normally needed for dealing with authenticating APIs in my experience (tho perhaps there are ways to use it i haven't considered yet).  

note, all functional-area `<Area>Api` classes have a no-arg ctor; these DO NOT use the default-client but instead create a new (uncustomized, unconfigured) `ApiClient` object which will never work for an authenticated API.

## Getting server info
```java
        ServerInfoApi api = new ServerInfoApi(ApiClients.getDefaultClient());
        try {
            log.info("server info - {}", api.serverinfoGet());
        } catch (ApiException e) {
            log.error("failure to get server info", e);
        }
```
