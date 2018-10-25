# Security Overview

SemTK security is based upon the assumption that you may deploy SemTK services behind a reverse proxy.  For security to work effectively, the following must happen:

*  all incoming ports are blocked except via a reverse proxy 
*  proxy authenticates and adds the header: **user_name** to all downstream calls

There are two layers of security described in the following sections:
1. Job security - insures that users only interact with jobs they own
2. Graph security - controls read/write access to graphs  (not yet released)

## Reserved security graphs, users, groups

These graphs, users, groups may have special privileges and may be created for unit testing.   These user names should not be allowed by the reverse proxy graphs and groups should be avoided:
* users starting with **testuser_**
* user groups starting with **securityTest**
* the graph "http://securityTest"

## Operating without security

* If there is no security proxy such that the **user_name** header is found, all REST calls will be authenticated to **anonymous**.
* If the **auth.graphName** property is missing or empty, no attempt at authorization will take place.

# Security properties

> &#35; How often to re-cache security into AuthorizationManager<br>
> auth.refreshFreqSeconds=300
>
> &#35; Name of the graph holding auth info (using jobEndpoint properties for rest of the connection) <br>
> auth.graphName=http://research.ge.com/semtk/services

Security uses the same endpoint as other semtk services, specified by
> .jobEndpointType
> .jobEndpointDomain
> .jobEndpointServerUrl
> .JobEndpointUsername
> .JobEndpointPassword

These are used by 
* the status and results services to load additional job administrators
* the query service to authorize queries by graph

# Job Security

The status and results services enforce authorization such that once a job is created, only its owner can perform any action pertaining to it.

Two exceptions exist:
1. The **AuthorizationManager** manages a list of job administrators, who can perform any action on any job
2. A safe piece of code behind the reverse proxy can declare itsself with the ThreadAuthenticator to be the _jobAdmin_, in which case it is executed as a job administrator.  This is used primarily for tasks such as the clean up of old jobs.

## Loading Job Administrators

Job administrators can be loaded using **auth_user_groups.json** from SparqlGraphLibrary's src/main/resources/nodegroups folder.  The group name "JobAdmin" will gain administrator access to jobs.

Alternatively, **src/main/resources/Semantics/SADL/authorization.sadl** describes the authorization model that is loaded along with instance data into the property **auth.graphName** described above.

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

## AuthorizationManager.java

This reads and caches information from the triplestore's security graph, and makes decisions on whether a thread is allowed to access a resource.  If not, it will throw an **AuthenticationException**