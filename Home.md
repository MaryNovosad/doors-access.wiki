# Doors access solution

Main idea of the solution is to give users a possibility to open doors not only with a physical tag but digitally (e.g. through their mobile phone) as well. Users should also be able to view their history of entrances to accessed doors.

## Proposed architecture
[[/images/architecture.jpg|ALT architecture]]
Door access events:
* sent from DoorsAccessAPI: DoorAccessGranted, DoorAccessDenied, DeactivatedDoorAccessAttempt
* sent from IoT side: DoorsOpened, DoorsClosed

Door access commands: OpenDoor, CloseDoor

## Identity server
Identity server is responsible for storing & managing user identities, performing registration & login and issuing tokens.
 
It is achieved by leveraging IdentityServer4 framework, which implements OpenID Connect and OAuth 2.0 protocols.
To protect the client application the authorization code flow + PKCE, which is an official recommendation for native applications and SPAs, was chosen.

Identity server is created as ASP NET Core Web Application targeting .NET 6.0.

Currently as a temporary solution identity server uses in-memory configuration and users (with 2 roles of ordinary user and administrator).
## Doors Access API
Doors Access API is a RESTful HTTP service responsible for mediating the process of door opening between the client (SPA/mobile app) and physical IoT devices.

ASP NET Core Web Application targeting .NET 6.0 is used.

Currently the service has such endpoints:
[[/images/swagger.jpg|ALT swagger]]
 
End-to-end across Doors Access API happy-path flow:
1. Administrator creates a door configuration (PUT endpoint from DoorsConfiguration section)
2. Administrator gives User A permission to open the door from step 1 (PUT endpoint from DoorsAccessManagement section)
3. User A opens the door (PUT endpoint from Doors section) through their device
4. Admin or User A can fetch the history and see that User A accessed the door from step 1 (GET endpoint from DoorsAccessHistory section). 

Note: user can only view his own history and administrator can see all users’ historical events.
User with Administrator role also can view, update and deactivate doors (GET, PUT, PATCH endpoints in DoorsConfiguration section).

Suggested additional functionality:
1. Introduce a door ownership feature – admin would make a user a door owner, and later on that user would have a possibility to grant door access to other users and make them door owners as well. Door owners also should be able to deactivate a door which they own.
2. Give user a possibility to close a door from their device, as user may open some door by mistake and may want to close them immediately, instead of waiting until the door closes on its own.
3. Add possibility to fetch doors access historical events within some datetime range; add possibility to fetch history per door for administrator.
4. Make it possible to load doors configuration and access management information not only manually by administrator, but externally as well. As an option, it can be achieved by creating a job which reads the data from the file storage and uploads it to the system.

Suggested technical improvements:
1. Extract the logic regarding doors access historical events to a separate microservice. 

   Doors Access History microservice could be represented as an Azure Function App. Communication would be done asynchronously in a publish-subscribe 
   manner via some Event Bus (e.g. Azure Service Bus).

   Publishers:
   *  Doors Access API would publish a DoorAccessGranted / DoorAccessDenied / DeactivatedDoorAccessAttempt event after processing a request from user to 
   open the door;
   *  IoT integration layer would publish a DoorsOpened, DoorsClosed event after processing the information from IoT Hub.

   Subscribers:
   * Service Bus triggered Doors Access History Azure Function which receives all kinds of events and saves them in persistent storage
   * Any other parties which may be interested in doors events analysis (for example, a reporting microservice)

   Doors Access History Function App will also contain HTTP-triggered Azure Function which would handle read operations.
   Benefits:
   * message broker would provide a build-in retry mechanism which would decrease the risk of losing some historical events due to potential network 
   issues;
   * it would be useful to scale Doors Access History microservice independently, as it would be a high-loaded part of the system (especially for write 
   operations);
   * saving historical events will be handled on the background, thus performance of main door opening functionality won't be degraded.

2.	Currently Doors Access API tracks door state, but in a long run it would be better to have only one source of truth regarding door state -  IoT devices sensors.
3.	It may make sense to use Guid as a door identifier to avoid possible collisions in case it may be needed to merge different door data sources together.

### Database
SQL server is used for data storage. Scheme:

[[/images/db.jpg|ALT db]]
 
Data access layer uses lightweight Dapper library to interact with the database, which should be enough as DAL logic is quite simple.

Relational SQL server database (compared to NoSQL) was chosen as the data is well structured, has strict schema and build-in support for ACID transactions. 

Performance requirements should also be met, lookups by indices would boost data reads a lot (at the same time, indices slow up upsert operations, but db read operations for checking whether a user has access to a door would strongly outnumber write operations, so we should pay more attention to their performance).

Looking far into the future and thinking about database scalability – database could be scaled vertically when required, max storage size is acceptable for the system needs.

Suggested technical improvements:
1.	Indices for speeding up data reads may be created (preferably based on the cloud provider’s performance recommendations; index by UserId+DoorId looks like a potential performance improvement).
2.	Door access historical events can be persisted in some NoSQL storage, and they can be enriched with some additional data like door name and door activation state to avoid the need to perform in-memory data joins when historical events info is aggregated. Historical events are read-only, so data consistency wouldn’t be harmed, and availability would improve. Also historical events would require the biggest amount of storage in the system, so horizontal partitioning would also be beneficial to be easy scalable. 

### Tests

Unit tests cover main domain logic with mocked database access.

Integration tests perform black box testing of end-to-end real-life flows as well as API layer validation and role-based authorization rules. Integration tests simulate interaction with a real server and database:
* Kestrel server with fake authentication implementation is configured;
* Local SQL server database is set up based on migration scripts (DbUp package is used for that), before each test run all data is cleaned up from the database with Respawn (to delegate a problem of establishing correct deletion order which exists thanks to foreign key constraints usage).

## IoT devices integration layer
IoT devices integration layer should consist of 2 serverless functions:
1.	Azure Function, which listens for OpenDoor/CloseDoor commands messages from Service Bus queue (which currently will be populated by Doors Access API only) and take care of them to reach the IoT devices.
2.	Azure Function, which listens for DoorsOpened/DoorsClosed events from IoT side and pass them along to Service bus topic (which currently will be processed by Doors Access History functions only).
It is also advised to track the IoT devices health status and IoT devices integration layer looks like an appropriate place to do that.


***
