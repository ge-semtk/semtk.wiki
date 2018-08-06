# Based on your reverse proxy

SemTK security is based upon the assumption that you may deploy SemTK services behind a reverse proxy.  For security to work effectively, the following must happen:

*  all incoming ports are blocked except via a reverse proxy 
*  proxy authenticates and adds the header: **user_name** to all downstream calls

There are two layers of security described in the following sections:
1. Job security - insures that users only interact with jobs they own
2. Graph security - controls read/write access to graphs  (not yet released)

## Operating without security

If no **user_name** header is found, all REST calls will be **anonymous**.  If no other security settings have been made, this will allow all actions to occur without security.

# Security JAVA code

Security-related objects are found in the SparqlGraphLibrary package **com.ge.research.semtk.auth**
except for HeadersManager.

## com.ge.research.semtk.sprintutillib.headers.HeadersManager

This insulates the non-spring-boot modules from sprintframwork.http.HttpHeaders by translating them into a com.ge.research.semtk.auth.HeaderTable before beginning the authentication process.  This starts the authentication process for any REST endpoint by adding an endpoint parameter
> public JSONObject endpointName(...,  @RequestHeader HttpHeaders headers) {
> HeadersManager.setHeaders(header)

This reads the appropriate headers and authenticates the thread with ThreadAuthenticator.

## ThreadAuthenticator.java

This class has static functions to parse HttpHeaders and hold the **user_name** in a ThreadLocal variable.

It also allows a piece of code (running behind the reverse proxy) to declare itself to be a _jobAdmin_ or _graphAdmin_.  This will enable cleanup of old jobs, etc.

The ThreadAuthenticator works with the RestClient to make sure that additional SemTK calls made out of this thread have the appropriate headers for downstream ThreadAuthenticators.
