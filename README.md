# Awesome .NET Libraries [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of 326 .NET libraries, frameworks and tools in 53 categories, grouped by the feature you need. Every entry says whether it is open source or commercial, and how mature it is.

Inspired by [awesome-dotnet-core](https://github.com/thangchung/awesome-dotnet-core). Contributions are welcome: read the [contribution guidelines](contributing.md) first.

Licenses and maturity scores were checked on 1 January 2027, against the latest stable version of each package. Licenses change, so confirm the terms of the version you install. This list is not legal advice.

## Contents

* [How to read the list](#how-to-read-the-list)
  * [License types](#license-types)
  * [Maturity score](#maturity-score)
* [Recent license changes](#recent-license-changes)
* [Libraries by feature](#libraries-by-feature)

## How to read the list

### License types

| Type | Entries | Meaning |
| --- | :-: | --- |
| 🟢 Open source | 258 | Under an OSI-approved license, with no paid edition needed. Check the License column for copyleft licenses such as LGPL and AGPL. |
| 🔵 Open core | 12 | The core is open source. Extra features, tools or editions are paid. |
| 🟡 Conditional | 28 | The same package is free for some users and paid for others, depending on revenue, type of use, or whether your code is closed source. This includes projects that charge a maintenance fee. |
| 🔴 Commercial | 26 | Proprietary. Production use needs a paid license, even if a trial or limited free edition exists. |
| ⚪ Free, not OSS | 2 | No cost, but the license is not an open source license. |

For client libraries, the type describes the library and not the service behind it. Bold text in a description points out costs and conditions.

### Maturity score

The score goes from 1 to 5 and adds up these points:

| Points | Criterion |
| :-: | --- |
| 1 | The first release was at least 5 years ago |
| 1 or 2 | The NuGet package has at least 1 million (1) or 50 million (2) total downloads |
| 1 | The latest stable version is 1.0 or higher |
| 1 | There was a release, including previews, in the last 12 months |

Two limits apply. A library with no release in 24 months gets at most 3, and one with an archived repository gets at most 2. The lowest score is 1.

A successor package inherits the age and downloads of the package it replaced, such as `Polly.Core` from `Polly`.

A score with an asterisk (\*) is an estimate. Those products are not distributed mainly through NuGet.org, so their age and adoption points are a judgment and not a measurement.

The score measures age, adoption and activity. It does not measure code quality, performance or fit for your project.

## Recent license changes

These libraries changed their terms in the last few years, or announced that they will. Check this table before you upgrade.

| Library | Last version under the old license | What changed |
| --- | --- | --- |
| TickerQ | 10.4.0 (MIT or Apache-2.0) | Source-available since 25 October 2026. Paid at USD 5M revenue and above. |
| PDFsharp and MigraDoc | 6.2.4 (MIT) | AGPL-3.0 or commercial since 6.5.0, October 2026. |
| Finbuckle.MultiTenant | 10.2.2 (Apache-2.0) | Maintenance fee on official packages since 11.0.0, November 2026. |
| Polly | Not applicable (still BSD-3-Clause) | Maintenance fee requested since 16 November 2026 from companies earning USD 20k or more from a product that uses it. |
| Verify | 32.0.1 (MIT) | Maintenance fee on official packages since 33.0.0, September 2026. |
| NPOI | 2.7.7 (Apache-2.0) | Maintenance fee on official packages since 2.8.0, April 2026. |
| MassTransit | 8.5.13 (Apache-2.0) | Commercial since 9.0.0, January 2026. |
| AutoMapper | 14.0.0 (MIT) | RPL-1.5 or commercial since 15.0, July 2025. |
| MediatR | 12.5.0 (Apache-2.0) | RPL-1.5 or commercial since 13.0.0, July 2025. |
| FluentAssertions | 7.2.2 (Apache-2.0) | Paid for commercial use since 8.0.0, January 2025. |
| Prism | 8.1.97 (MIT) | Community or commercial license since 9.0, August 2024. |
| ImageSharp | 2.1.13 (Apache-2.0) | Six Labors Split License since 3.0.0, March 2023. |
| Ardalis.Specification and Ardalis.GuardClauses | 10.0.0 and 6.0.0 (MIT) | Commercial license [announced](https://ardalis.com/some-ardalis-packages-going-commercial/) for later versions. |

A maintenance fee applies to the published packages, while the source code stays open. See [opensourcemaintenancefee.org](https://opensourcemaintenancefee.org) for how it works.

## Libraries by feature

* [Application Frameworks](#application-frameworks)
* [API: REST and OpenAPI](#api-rest-and-openapi)
* [API: GraphQL and gRPC](#api-graphql-and-grpc)
* [HTTP Clients](#http-clients)
* [API Gateway and Reverse Proxy](#api-gateway-and-reverse-proxy)
* [Real-time and WebSocket](#real-time-and-websocket)
* [Authentication and Authorization](#authentication-and-authorization)
* [Security and Cryptography](#security-and-cryptography)
* [ORM and Micro-ORM](#orm-and-micro-orm)
* [EF Core Extensions](#ef-core-extensions)
* [Database Drivers and Clients](#database-drivers-and-clients)
* [Embedded and Document Databases](#embedded-and-document-databases)
* [Database Migrations](#database-migrations)
* [Caching](#caching)
* [Messaging and Event Bus](#messaging-and-event-bus)
* [Mediator and CQRS](#mediator-and-cqrs)
* [Event Sourcing](#event-sourcing)
* [Background Jobs and Scheduling](#background-jobs-and-scheduling)
* [Workflow, State Machine and Rules](#workflow-state-machine-and-rules)
* [Distributed Systems and Microservices](#distributed-systems-and-microservices)
* [Resilience and Rate Limiting](#resilience-and-rate-limiting)
* [Dependency Injection](#dependency-injection)
* [Object Mapping](#object-mapping)
* [Validation](#validation)
* [Logging](#logging)
* [Monitoring and Observability](#monitoring-and-observability)
* [Configuration and Feature Flags](#configuration-and-feature-flags)
* [Multi-tenancy](#multi-tenancy)
* [Serialization and Data Formats](#serialization-and-data-formats)
* [Excel, Word and Office](#excel-word-and-office)
* [PDF](#pdf)
* [Reporting](#reporting)
* [Images and Graphics](#images-and-graphics)
* [Barcode and OCR](#barcode-and-ocr)
* [Audio and Video](#audio-and-video)
* [Charts](#charts)
* [Blazor UI Components](#blazor-ui-components)
* [Desktop and Mobile UI](#desktop-and-mobile-ui)
* [Command Line](#command-line)
* [AI and Machine Learning](#ai-and-machine-learning)
* [Search](#search)
* [Email, SMS and Notifications](#email-sms-and-notifications)
* [Files, Storage and Networking](#files-storage-and-networking)
* [Templates, HTML and Markdown](#templates-html-and-markdown)
* [CMS and E-commerce](#cms-and-e-commerce)
* [Localization and Text](#localization-and-text)
* [Functional and Domain Primitives](#functional-and-domain-primitives)
* [Date, Math and Geospatial](#date-math-and-geospatial)
* [Metaprogramming and AOP](#metaprogramming-and-aop)
* [Unit Testing](#unit-testing)
* [Integration, UI and Load Testing](#integration-ui-and-load-testing)
* [Code Quality and Performance](#code-quality-and-performance)
* [Build and Deployment](#build-and-deployment)

### Application Frameworks

Opinionated foundations for a whole application.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ABP Framework](https://github.com/abpframework/abp) | 🔵 Open core | LGPL-3.0-only | 4/5 | Modular application framework with DDD, multi-tenancy and ready-made modules. **Paid tiers add pro modules, UI themes and tooling.** |
| [ASP.NET Boilerplate](https://github.com/aspnetboilerplate/aspnetboilerplate) | 🟢 Open source | MIT | 4/5 | Predecessor of ABP, still maintained for existing applications. |
| [CSLA .NET](https://github.com/MarimerLLC/csla) | 🟢 Open source | MIT | 4/5 | Business-object framework with rules, authorization and data portal. |
| [Orchard Core](https://github.com/OrchardCMS/OrchardCore) | 🟢 Open source | BSD-3-Clause | 4/5 | Modular, multi-tenant application framework (also a CMS). |
| [ServiceStack](https://github.com/ServiceStack/ServiceStack) | 🟡 Conditional | AGPL-3.0 or commercial | 4/5 | Message-based web services framework with its own ORM, serializers and clients. **Free for individuals, small apps within quotas and open source projects.** |

### API: REST and OpenAPI

Building and documenting HTTP APIs.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ASP.NET Core OData](https://github.com/OData/AspNetCoreOData) | 🟢 Open source | MIT | 5/5 | OData v4 endpoints and query options. |
| [Asp.Versioning](https://github.com/dotnet/aspnet-api-versioning) | 🟢 Open source | MIT | 5/5 | API versioning for minimal APIs, controllers and OData. |
| [NSwag](https://github.com/RicoSuter/NSwag) | 🟢 Open source | MIT | 5/5 | OpenAPI generation plus C# and TypeScript client generation. |
| [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) | 🟢 Open source | MIT | 5/5 | Generates OpenAPI documents and hosts Swagger UI. |
| [Carter](https://github.com/CarterCommunity/Carter) | 🟢 Open source | MIT | 4/5 | Groups minimal API routes into modules. |
| [FastEndpoints](https://github.com/FastEndpoints/FastEndpoints) | 🟢 Open source | MIT | 4/5 | Endpoint-per-class alternative to controllers and minimal APIs. |
| [Scalar](https://github.com/scalar/scalar) | 🟢 Open source | MIT | 4/5 | Modern API reference UI for OpenAPI documents. |

### API: GraphQL and gRPC

Schema-first and contract-first APIs.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [GraphQL.NET](https://github.com/graphql-dotnet/graphql-dotnet) | 🟢 Open source | MIT | 5/5 | Long-standing GraphQL implementation for .NET. |
| [grpc-dotnet](https://github.com/grpc/grpc-dotnet) | 🟢 Open source | Apache-2.0 | 5/5 | Official gRPC server and client for .NET. |
| [Hot Chocolate](https://github.com/ChilliCream/graphql-platform) | 🟢 Open source | MIT | 5/5 | GraphQL server with DataLoader, filtering and federation support. |
| [MagicOnion](https://github.com/Cysharp/MagicOnion) | 🟢 Open source | MIT | 4/5 | RPC and real-time streaming on gRPC, popular with Unity clients. |
| [protobuf-net.Grpc](https://github.com/protobuf-net/protobuf-net.Grpc) | 🟢 Open source | Apache-2.0 | 4/5 | Code-first gRPC without `.proto` files. |
| [GraphQL.Client](https://github.com/graphql-dotnet/graphql-client) | 🟢 Open source | MIT | 3/5 | GraphQL client with subscription support. |

### HTTP Clients

Calling other services.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Refit](https://github.com/reactiveui/refit) | 🟢 Open source | MIT | 5/5 | Turns a REST API into a typed C# interface. |
| [RestSharp](https://github.com/restsharp/RestSharp) | 🟢 Open source | Apache-2.0 | 5/5 | Simple REST client on top of `HttpClient`. |
| [Kiota](https://github.com/microsoft/kiota) | 🟢 Open source | MIT | 4/5 | Generates API clients from OpenAPI descriptions. |
| [Flurl](https://github.com/tmenier/Flurl) | 🟢 Open source | MIT | 3/5 | Fluent URL builder and HTTP client. |

### API Gateway and Reverse Proxy

Routing traffic to backend services.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Ocelot](https://github.com/ThreeMammals/Ocelot) | 🟢 Open source | MIT | 4/5 | Configuration-driven API gateway. |
| [YARP](https://github.com/dotnet/yarp) | 🟢 Open source | MIT | 4/5 | Microsoft's toolkit for building reverse proxies. |

### Real-time and WebSocket

Pushing data to connected clients.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [SignalR client](https://github.com/dotnet/aspnetcore) | 🟢 Open source | MIT | 5/5 | Client for ASP.NET Core SignalR (the server ships with ASP.NET Core). |
| [Websocket.Client](https://github.com/Marfusios/websocket-client) | 🟢 Open source | MIT | 4/5 | WebSocket client with automatic reconnection. |
| [Fleck](https://github.com/statianzo/Fleck) | 🟢 Open source | MIT | 3/5 | Small WebSocket server with no ASP.NET dependency. |
| [SuperSocket](https://github.com/kerryjiang/SuperSocket) | 🟢 Open source | Apache-2.0 | 2/5 | Extensible socket server framework with WebSocket support. |

### Authentication and Authorization

Identity, tokens and access control.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Microsoft.Identity.Web](https://github.com/AzureAD/microsoft-identity-web) | 🟢 Open source | MIT | 5/5 | Microsoft Entra ID sign-in and token acquisition for ASP.NET Core. |
| [AspNet.Security.OAuth.Providers](https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers) | 🟢 Open source | Apache-2.0 | 4/5 | Social sign-in providers (GitHub, LinkedIn, Discord and many more). |
| [Casbin.NET](https://github.com/apache/casbin-Casbin.NET) | 🟢 Open source | Apache-2.0 | 4/5 | Policy engine for ACL, RBAC and ABAC models. |
| [Duende IdentityServer](https://github.com/DuendeSoftware/products) | 🟡 Conditional | Duende license | 4/5 | OAuth 2.0 / OpenID Connect server, successor of IdentityServer4. **Free community edition under USD 1M revenue and USD 3M capital.** |
| [Fido2NetLib](https://github.com/passwordless-lib/fido2-net-lib) | 🟢 Open source | MIT | 4/5 | FIDO2 / WebAuthn server library for passkeys. |
| [OpenIddict](https://github.com/openiddict/openiddict-core) | 🟢 Open source | Apache-2.0 | 4/5 | OAuth 2.0 / OpenID Connect server, client and validation stack. |
| [Keycloak.AuthServices](https://github.com/NikiforovAll/keycloak-authorization-services-dotnet) | 🟢 Open source | MIT | 3/5 | Keycloak authentication and authorization for ASP.NET Core. |

### Security and Cryptography

Hashing, encryption and hardening.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [BCrypt.Net-Next](https://github.com/BcryptNet/bcrypt.net) | 🟢 Open source | MIT | 5/5 | bcrypt password hashing. |
| [Bouncy Castle](https://github.com/bcgit/bc-csharp) | 🟢 Open source | MIT | 5/5 | Broad set of cryptographic algorithms and protocols. |
| [HtmlSanitizer](https://github.com/mganss/HtmlSanitizer) | 🟢 Open source | MIT | 5/5 | Cleans HTML to prevent XSS. |
| [NSec](https://github.com/ektrah/nsec) | 🟢 Open source | MIT | 4/5 | Modern cryptography API on top of libsodium. |
| [NetEscapades.SecurityHeaders](https://github.com/andrewlock/NetEscapades.AspNetCore.SecurityHeaders) | 🟢 Open source | MIT | 3/5 | Security headers, including CSP with nonces. |
| [NWebsec](https://github.com/NWebsec/NWebsec) | 🟢 Open source | BSD-3-Clause | 3/5 | Security headers for ASP.NET Core. |

### ORM and Micro-ORM

Mapping objects to relational data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Dapper](https://github.com/DapperLib/Dapper) | 🟢 Open source | Apache-2.0 | 5/5 | Micro-ORM that maps raw SQL results to objects. |
| [Entity Framework Core](https://github.com/dotnet/efcore) | 🟢 Open source | MIT | 5/5 | Microsoft's full ORM with LINQ, change tracking and migrations. |
| [NHibernate](https://github.com/nhibernate/nhibernate-core) | 🟢 Open source | LGPL-2.1-only | 5/5 | Mature full ORM ported from Java's Hibernate. |
| [FreeSql](https://github.com/dotnetcore/FreeSql) | 🟢 Open source | MIT | 4/5 | Feature-rich ORM supporting many database engines. |
| [LINQ to DB](https://github.com/linq2db/linq2db) | 🟢 Open source | MIT | 4/5 | Type-safe LINQ queries close to raw SQL, no change tracking. |
| [LLBLGen Pro](https://www.llblgen.com/) | 🔴 Commercial | Proprietary | 4/5 | Entity designer and ORM runtime. |
| [RepoDB](https://github.com/mikependon/RepoDB) | 🟢 Open source | Apache-2.0 | 4/5 | Hybrid ORM between Dapper and EF Core, with bulk operations. |
| [SqlSugar](https://github.com/DotNetNext/SqlSugar) | 🟢 Open source | MIT (repo), Apache-2.0 (package) | 4/5 | ORM with broad database support, popular in China. |

### EF Core Extensions

Add-ons for Entity Framework Core.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [EFCore.BulkExtensions](https://github.com/borisdj/EFCore.BulkExtensions) | 🟡 Conditional | Dual: community or commercial | 5/5 | Bulk insert, update, delete and merge. **Free under USD 1M revenue, for non-profits and for open source.** |
| [EFCore.NamingConventions](https://github.com/efcore/EFCore.NamingConventions) | 🟢 Open source | Apache-2.0 | 5/5 | snake_case and other naming conventions. |
| [Entity Framework Extensions](https://entityframework-extensions.net/) | 🔴 Commercial | Proprietary | 5/5 | High-performance bulk operations from ZZZ Projects. |
| [Ardalis.Specification](https://github.com/ardalis/Specification) | 🟢 Open source | MIT | 4/5 | Specification pattern for reusable queries. **10.0.0 is MIT; later versions move to a commercial license, free under USD 5M revenue and USD 10M capital.** |
| [Audit.NET](https://github.com/thepirat000/Audit.NET) | 🟢 Open source | MIT | 4/5 | Audit trails for EF Core, Web API and arbitrary operations. |
| [EF Core Power Tools](https://github.com/ErikEJ/EFCorePowerTools) | 🟢 Open source | MIT | 4/5\* | Reverse engineering, diagrams and other design-time tooling. |
| [EntityFramework.Exceptions](https://github.com/Giorgi/EntityFramework.Exceptions) | 🟢 Open source | Apache-2.0 | 4/5 | Typed exceptions for constraint violations. |

### Database Drivers and Clients

Talking to a specific database.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Microsoft.Data.SqlClient](https://github.com/dotnet/SqlClient) | 🟢 Open source | MIT | 5/5 | SQL Server and Azure SQL. |
| [Microsoft.Data.Sqlite](https://github.com/dotnet/efcore) | 🟢 Open source | MIT | 5/5 | SQLite. |
| [MongoDB C# Driver](https://github.com/mongodb/mongo-csharp-driver) | 🟢 Open source | Apache-2.0 | 5/5 | MongoDB. |
| [MySql.Data (Connector/NET)](https://github.com/mysql/mysql-connector-net) | 🟡 Conditional | GPL-2.0 with FOSS exception, or commercial | 5/5 | Oracle's official MySQL driver. **Closed-source distribution may need Oracle's commercial license.** |
| [MySqlConnector](https://github.com/mysql-net/MySqlConnector) | 🟢 Open source | MIT | 5/5 | MySQL and MariaDB, async throughout. |
| [Npgsql](https://github.com/npgsql/npgsql) | 🟢 Open source | PostgreSQL | 5/5 | PostgreSQL. |
| [ODP.NET Core](https://www.oracle.com/database/technologies/appdev/dotnet/odp.html) | ⚪ Free, not OSS | Oracle free-use terms | 5/5 | Oracle Database driver. **Closed source.** |
| [StackExchange.Redis](https://github.com/seredis/StackExchange.Redis) | 🟢 Open source | MIT | 5/5 | Redis and compatible servers. |
| [Cassandra C# Driver](https://github.com/datastax/csharp-driver) | 🟢 Open source | Apache-2.0 | 4/5 | Apache Cassandra, from DataStax. |
| [dotConnect](https://www.devart.com/dotconnect/) | 🔴 Commercial | Proprietary | 4/5 | ADO.NET providers for databases and cloud services. |
| [Neo4j .NET Driver](https://github.com/neo4j/neo4j-dotnet-driver) | 🟢 Open source | Apache-2.0 | 4/5 | Neo4j graph database. |

### Embedded and Document Databases

Databases designed around .NET.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [LiteDB](https://github.com/litedb-org/LiteDB) | 🟢 Open source | MIT | 5/5 | Serverless document database in a single file. |
| [Couchbase Lite](https://github.com/couchbase/couchbase-lite-net) | 🔵 Open core | Apache-2.0 (source), vendor terms (packages) | 4/5 | Embedded JSON database with sync. **Enterprise Edition is commercial.** |
| [Marten](https://github.com/JasperFx/marten) | 🟢 Open source | MIT | 4/5 | Document database and event store on PostgreSQL. |
| [RavenDB Client](https://github.com/ravendb/ravendb) | 🟡 Conditional | MIT (client), RavenDB EULA (server) | 4/5 | Client for the RavenDB document database. **Server needs a license; a limited community license is free.** |

### Database Migrations

Versioning a schema.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [DbUp](https://github.com/DbUp/DbUp) | 🟢 Open source | MIT | 5/5 | Runs SQL scripts once and tracks them. |
| [FluentMigrator](https://github.com/fluentmigrator/fluentmigrator) | 🟢 Open source | Apache-2.0 | 5/5 | Migrations written in C#. |
| [Evolve](https://github.com/lecaillon/Evolve) | 🟢 Open source | MIT | 3/5 | Flyway-style plain SQL migrations. |
| [grate](https://github.com/grate-devs/grate) | 🟢 Open source | MIT | 3/5 | SQL-first migration tool, successor of RoundhousE. |

### Caching

In-memory and distributed cache.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [FusionCache](https://github.com/ZiggyCreatures/FusionCache) | 🟢 Open source | MIT | 5/5 | Hybrid cache with stampede protection, fail-safe and backplane. |
| [BitFaster.Caching](https://github.com/bitfaster/BitFaster.Caching) | 🟢 Open source | MIT | 4/5 | Fast concurrent LRU and LFU in-memory caches. |
| [CacheManager](https://github.com/MichaCo/CacheManager) | 🟢 Open source | Apache-2.0 | 4/5 | Cache abstraction with multi-layer support. |
| [HybridCache](https://github.com/dotnet/extensions) | 🟢 Open source | MIT | 4/5 | Microsoft's two-level cache with stampede protection. |
| [NCache](https://github.com/Alachisoft/NCache) | 🔵 Open core | Apache-2.0 (source), vendor terms (packages) | 4/5 | Distributed cache server written in .NET. **Enterprise edition is commercial.** |
| [EasyCaching](https://github.com/dotnetcore/EasyCaching) | 🟢 Open source | MIT | 3/5 | One API over several cache providers. |

### Messaging and Event Bus

Queues, brokers and service buses.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Confluent.Kafka](https://github.com/confluentinc/confluent-kafka-dotnet) | 🟢 Open source | Apache-2.0 | 5/5 | Kafka client based on librdkafka. |
| [EasyNetQ](https://github.com/EasyNetQ/EasyNetQ) | 🟢 Open source | MIT | 5/5 | Simplified RabbitMQ API. |
| [MassTransit](https://github.com/MassTransit/MassTransit) | 🟡 Conditional | Massient license | 5/5 | Service bus with sagas, retries and many transports. **v9+ needs a license, free on request under USD 1M revenue; v8 stays Apache-2.0.** |
| [NServiceBus](https://github.com/Particular/NServiceBus) | 🟡 Conditional | RPL-1.5 or commercial | 5/5 | Service bus with sagas, outbox and monitoring tools. **Free for development, with a limited community tier; paid in production beyond it.** |
| [RabbitMQ .NET Client](https://github.com/rabbitmq/rabbitmq-dotnet-client) | 🟢 Open source | Apache-2.0 OR MPL-2.0 | 5/5 | Official RabbitMQ client. |
| [Rebus](https://github.com/rebus-org/Rebus) | 🔵 Open core | MIT | 5/5 | Lean service bus with sagas. **Rebus Pro adds commercial tooling and support.** |
| [Brighter](https://github.com/BrighterCommand/Brighter) | 🟢 Open source | MIT | 4/5 | Command processor and messaging with outbox support. |
| [CAP](https://github.com/dotnetcore/CAP) | 🟢 Open source | MIT | 4/5 | Event bus built on the outbox pattern, with dashboard. |
| [KafkaFlow](https://github.com/Farfetch/kafkaflow) | 🟢 Open source | MIT | 4/5 | Kafka consumer and producer framework with middleware. |
| [MQTTnet](https://github.com/dotnet/MQTTnet) | 🟢 Open source | MIT | 4/5 | MQTT client and broker. |
| [NetMQ](https://github.com/zeromq/netmq) | 🟢 Open source | LGPL-3.0 | 4/5 | ZeroMQ implemented in C#. |
| [SlimMessageBus](https://github.com/zarusz/SlimMessageBus) | 🟢 Open source | Apache-2.0 | 3/5 | Light message bus facade over common brokers. |
| [Wolverine](https://github.com/JasperFx/wolverine) | 🟢 Open source | MIT | 3/5 | Messaging and in-process mediator with durable outbox. |

### Mediator and CQRS

In-process command and query handling.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [MediatR](https://github.com/LuckyPennySoftware/MediatR) | 🟡 Conditional | RPL-1.5 or commercial | 5/5 | The best-known mediator library. **v13+ is free under USD 5M revenue and USD 10M capital, paid above; v12 stays Apache-2.0.** |
| [Mediator](https://github.com/martinothamar/Mediator) | 🟢 Open source | MIT | 4/5 | Source-generated mediator with a MediatR-like API. |
| [LiteBus](https://github.com/litenova/LiteBus) | 🟢 Open source | MIT | 3/5 | Separate command, query and event mediators. |
| [Cortex.Mediator](https://github.com/buildersoftio/cortex) | 🟢 Open source | MIT | 2/5 | Mediator with pipeline behaviors for commands and queries. |

### Event Sourcing

Storing state as events.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [EventFlow](https://github.com/eventflow/EventFlow) | 🟢 Open source | MIT | 4/5 | CQRS and event sourcing framework. |
| [KurrentDB Client](https://github.com/kurrent-io/KurrentDB-Client-Dotnet) | 🟢 Open source | Apache-2.0 | 4/5 | Client for KurrentDB, formerly EventStoreDB. |
| [Eventuous](https://github.com/Eventuous/eventuous) | 🟢 Open source | Apache-2.0 | 2/5 | Lightweight event sourcing library. |

### Background Jobs and Scheduling

Running work outside the request.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Hangfire](https://github.com/HangfireIO/Hangfire) | 🔵 Open core | LGPL-3.0 or commercial | 5/5 | Persistent background jobs with a dashboard. **Hangfire Pro adds batches and faster Redis storage.** |
| [Quartz.NET](https://github.com/quartznet/quartznet) | 🟢 Open source | Apache-2.0 | 5/5 | Full-featured scheduler with cron triggers and clustering. |
| [NCrontab](https://github.com/atifaziz/NCrontab) | 🟢 Open source | Apache-2.0 | 4/5 | Parses cron expressions and computes occurrences. |
| [Coravel](https://github.com/jamesmh/coravel) | 🟢 Open source | MIT | 3/5 | Near-zero-config scheduling, queuing and mailing. |
| [TickerQ](https://github.com/Arcenox-co/TickerQ) | 🟡 Conditional | TickerQ source-available license | 3/5 | Source-generated scheduler with EF Core storage and dashboard. **Since 25 Oct 2026, paid at USD 5M revenue and above; 10.4.0 and earlier stay MIT or Apache-2.0.** |

### Workflow, State Machine and Rules

Modeling processes and decisions.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Durable Task Framework](https://github.com/Azure/durabletask) | 🟢 Open source | Apache-2.0 | 5/5 | Long-running orchestrations in code. |
| [Elsa Workflows](https://github.com/elsa-workflows/elsa-core) | 🟢 Open source | MIT | 4/5 | Workflow engine with a visual designer. |
| [NRules](https://github.com/NRules/NRules) | 🟢 Open source | MIT | 4/5 | Rete-based production rules engine. |
| [RulesEngine](https://github.com/microsoft/RulesEngine) | 🟢 Open source | MIT | 4/5 | JSON-defined business rules. |
| [Stateless](https://github.com/dotnet-state-machine/stateless) | 🟢 Open source | Apache-2.0 | 4/5 | State machines defined in code. |
| [Workflow Core](https://github.com/danielgerlag/workflow-core) | 🟢 Open source | MIT | 4/5 | Lightweight embeddable workflow engine. |
| [Workflow Engine](https://workflowengine.io/) | 🟡 Conditional | Optimajet EULA | 4/5 | Embeddable workflow engine with an HTML5 designer. **Free edition for internal use within limits, with the vendor logo shown.** |
| [Temporal .NET SDK](https://github.com/temporalio/sdk-dotnet) | 🟢 Open source | MIT | 3/5 | Durable execution on a Temporal server. |

### Distributed Systems and Microservices

Actors, coordination and cloud-native.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Akka.NET](https://github.com/akkadotnet/akka.net) | 🟢 Open source | Apache-2.0 | 4/5 | Actor model toolkit with clustering and streams. |
| [Dapr .NET SDK](https://github.com/dapr/dotnet-sdk) | 🟢 Open source | Apache-2.0 | 4/5 | SDK for the Dapr runtime. |
| [DistributedLock](https://github.com/madelson/DistributedLock) | 🟢 Open source | MIT | 4/5 | Distributed locks over SQL, Redis, ZooKeeper and more. |
| [Orleans](https://github.com/dotnet/orleans) | 🟢 Open source | MIT | 4/5 | Virtual actor framework. |
| [Proto.Actor](https://github.com/asynkron/protoactor-dotnet) | 🟢 Open source | Apache-2.0 | 4/5 | Cross-platform actors for .NET and Go. |
| [Steeltoe](https://github.com/SteeltoeOSS/Steeltoe) | 🟢 Open source | Apache-2.0 | 4/5 | Service discovery, configuration and Cloud Foundry integration. |
| [.NET Aspire](https://github.com/microsoft/aspire) | 🟢 Open source | MIT | 3/5 | Orchestration, service defaults and dashboard for distributed apps. |

### Resilience and Rate Limiting

Handling failure and load.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Polly](https://github.com/App-vNext/Polly) | 🟡 Conditional | BSD-3-Clause, maintenance fee | 5/5 | Retry, circuit breaker, timeout, hedging and rate limiting. **From 16 Nov 2026, companies earning USD 20k+ from a product using it are asked to pay USD 20 a month.** |
| [Microsoft.Extensions.Http.Resilience](https://github.com/dotnet/extensions) | 🟢 Open source | MIT | 4/5 | Polly-based resilience handlers for `HttpClient`. |
| [AspNetCoreRateLimit](https://github.com/stefanprodan/AspNetCoreRateLimit) | 🟢 Open source | MIT | 3/5 | IP and client rate limiting; ASP.NET Core now has built-in middleware. |

### Dependency Injection

Containers and registration helpers.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Autofac](https://github.com/autofac/Autofac) | 🟢 Open source | MIT | 5/5 | Feature-rich container with modules and lifetime scopes. |
| [Simple Injector](https://github.com/simpleinjector/SimpleInjector) | 🟢 Open source | MIT | 5/5 | Strict container with configuration diagnostics. |
| [DryIoc](https://github.com/dadhi/DryIoc) | 🟢 Open source | MIT | 4/5 | Small and fast container. |
| [Lamar](https://github.com/JasperFx/lamar) | 🟢 Open source | MIT | 4/5 | Successor of StructureMap. |
| [Scrutor](https://github.com/khellang/Scrutor) | 🟢 Open source | MIT | 4/5 | Assembly scanning and decoration for the built-in container. |
| [Castle Windsor](https://github.com/castleproject/Windsor) | 🟢 Open source | Apache-2.0 | 3/5 | Mature container with interception. |
| [Pure.DI](https://github.com/DevTeam/Pure.DI) | 🟢 Open source | MIT | 3/5 | Compile-time composition with no container at run time. |
| [Jab](https://github.com/pakrym/jab) | 🟢 Open source | MIT | 1/5 | Compile-time container using source generators. |

### Object Mapping

Converting between types.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [AutoMapper](https://github.com/LuckyPennySoftware/AutoMapper) | 🟡 Conditional | RPL-1.5 or commercial | 5/5 | Convention-based mapper. **v15+ is free under USD 5M revenue and USD 10M capital, paid above; v14 stays MIT.** |
| [Mapster](https://github.com/MapsterMapper/Mapster) | 🟢 Open source | MIT | 5/5 | Fast mapper with optional code generation. |
| [Mapperly](https://github.com/riok/mapperly) | 🟢 Open source | Apache-2.0 | 3/5 | Source-generated mappers with no reflection. |

### Validation

Checking input and guarding arguments.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Ardalis.GuardClauses](https://github.com/ardalis/GuardClauses) | 🟢 Open source | MIT | 5/5 | Extensible guard clauses. **6.0.0 is MIT; later versions move to a commercial license, free under USD 5M revenue and USD 10M capital.** |
| [FluentValidation](https://github.com/FluentValidation/FluentValidation) | 🟢 Open source | Apache-2.0 | 5/5 | Strongly typed validation rules. |
| [MiniValidation](https://github.com/DamianEdwards/MiniValidation) | 🟢 Open source | MIT | 3/5 | Data annotation validation for minimal APIs and console apps. |

### Logging

Recording what happened.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [log4net](https://github.com/apache/logging-log4net) | 🟢 Open source | Apache-2.0 | 5/5 | Classic logger from the Apache project. |
| [NLog](https://github.com/NLog/NLog) | 🟢 Open source | BSD-3-Clause | 5/5 | Flexible routing and many targets. |
| [Seq](https://datalust.co/) | 🔴 Commercial | Proprietary (server), Apache-2.0 (sink) | 5/5 | Self-hosted search and analysis server for structured logs. **Free single-user license.** |
| [Serilog](https://github.com/serilog/serilog) | 🟢 Open source | Apache-2.0 | 5/5 | Structured logging with a large set of sinks. |
| [ZLogger](https://github.com/Cysharp/ZLogger) | 🟢 Open source | MIT | 4/5 | Zero-allocation logger for Microsoft.Extensions.Logging. |

### Monitoring and Observability

Metrics, traces, errors and health.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Elastic APM Agent](https://github.com/elastic/apm-agent-dotnet) | 🟢 Open source | Apache-2.0 | 5/5 | Application performance agent for Elastic. |
| [OpenTelemetry .NET](https://github.com/open-telemetry/opentelemetry-dotnet) | 🟢 Open source | Apache-2.0 | 5/5 | Vendor-neutral traces, metrics and logs. |
| [Sentry .NET SDK](https://github.com/getsentry/sentry-dotnet) | 🟢 Open source | MIT | 5/5 | Error and performance monitoring client. **The hosted service has paid plans.** |
| [AspNetCore.Diagnostics.HealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks) | 🟢 Open source | Apache-2.0 | 3/5 | Health checks for common dependencies, with a UI. |
| [MiniProfiler](https://github.com/MiniProfiler/dotnet) | 🟢 Open source | MIT | 3/5 | In-page timing of requests and queries. |
| [prometheus-net](https://github.com/prometheus-net/prometheus-net) | 🟢 Open source | MIT | 3/5 | Prometheus metrics exporter. |

### Configuration and Feature Flags

Changing behavior without redeploying.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [LaunchDarkly .NET SDK](https://github.com/launchdarkly/dotnet-core) | 🟢 Open source | Apache-2.0 | 5/5 | Client for LaunchDarkly. **The hosted service is commercial.** |
| [Microsoft.FeatureManagement](https://github.com/microsoft/FeatureManagement-Dotnet) | 🟢 Open source | MIT | 5/5 | Feature flags on top of .NET configuration. |
| [DotNetEnv](https://github.com/tonerdo/dotnet-env) | 🟢 Open source | MIT | 4/5 | Loads `.env` files. |
| [Unleash .NET SDK](https://github.com/Unleash/unleash-dotnet-sdk) | 🟢 Open source | Apache-2.0 | 4/5 | Client for the Unleash feature flag server. |
| [OpenFeature .NET SDK](https://github.com/open-feature/dotnet-sdk) | 🟢 Open source | Apache-2.0 | 3/5 | Vendor-neutral feature flag API. |

### Multi-tenancy

Serving several customers from one app.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Finbuckle.MultiTenant](https://github.com/Finbuckle/Finbuckle.MultiTenant) | 🟡 Conditional | Apache-2.0 (source), fee EULA (packages) | 4/5 | Tenant resolution and per-tenant options, stores and auth. **v11+ official packages carry a maintenance fee from USD 1M revenue.** |

### Serialization and Data Formats

JSON, binary, CSV and YAML.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [CsvHelper](https://github.com/JoshClose/CsvHelper) | 🟢 Open source | MS-PL OR Apache-2.0 | 5/5 | Reads and writes CSV with class mapping. |
| [Google.Protobuf](https://github.com/protocolbuffers/protobuf) | 🟢 Open source | BSD-3-Clause | 5/5 | Official Protocol Buffers runtime. |
| [MessagePack for C#](https://github.com/Cysharp/MessagePack-CSharp) | 🟢 Open source | MIT | 5/5 | Fast MessagePack serializer. |
| [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) | 🟢 Open source | MIT | 5/5 | The classic JSON library. |
| [protobuf-net](https://github.com/protobuf-net/protobuf-net) | 🟢 Open source | Apache-2.0 | 5/5 | Protocol Buffers with idiomatic .NET contracts. |
| [YamlDotNet](https://github.com/YamlDotNet/YamlDotNet) | 🟢 Open source | MIT | 5/5 | YAML parser and serializer. |
| [Tomlyn](https://github.com/xoofx/Tomlyn) | 🟢 Open source | BSD-2-Clause | 4/5 | TOML parser and serializer. |
| [MemoryPack](https://github.com/Cysharp/MemoryPack) | 🟢 Open source | MIT | 3/5 | Zero-encoding binary serializer for C# and Unity. |
| [Sep](https://github.com/nietras/Sep) | 🟢 Open source | MIT | 2/5 | SIMD-accelerated CSV parser. |

### Excel, Word and Office

Working with office documents.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Aspose.Total](https://products.aspose.com/total/net/) | 🔴 Commercial | Proprietary | 5/5 | Document APIs for Excel, Word, PDF and more. |
| [EPPlus](https://github.com/EPPlusSoftware/EPPlus) | 🟡 Conditional | PolyForm Noncommercial or commercial | 5/5 | Spreadsheets with formulas, charts and pivot tables. **Free for noncommercial use only.** |
| [ExcelDataReader](https://github.com/ExcelDataReader/ExcelDataReader) | 🟢 Open source | MIT | 5/5 | Read-only access to `.xls` and `.xlsx`. |
| [NPOI](https://github.com/nissl-lab/npoi) | 🟡 Conditional | Apache-2.0 (source), fee EULA (packages) | 5/5 | Port of Apache POI, including legacy `.xls`. **v2.8+ official packages carry a maintenance fee from USD 10k revenue.** |
| [Open XML SDK](https://github.com/dotnet/Open-XML-SDK) | 🟢 Open source | MIT | 5/5 | Low-level access to Office documents. |
| [ClosedXML](https://github.com/ClosedXML/ClosedXML) | 🟢 Open source | MIT | 4/5 | Friendly API for `.xlsx` files. |
| [GemBox.Bundle](https://www.gemboxsoftware.com/) | 🔴 Commercial | Proprietary | 4/5 | Office, PDF and email components. **Free mode with size limits.** |
| [Spire.Office](https://www.e-iceblue.com/Introduce/spire-office-for-net.html) | 🔴 Commercial | Proprietary | 4/5 | Office document components. **Limited free editions.** |
| [Syncfusion Document SDK](https://www.syncfusion.com/document-sdk) | 🟡 Conditional | Syncfusion license | 4/5 | Excel, Word, PDF and PowerPoint libraries. **Free community license under USD 1M revenue, 5 developers and 10 employees.** |
| [MiniExcel](https://github.com/mini-software/MiniExcel) | 🟢 Open source | Apache-2.0 | 2/5 | Low-memory streaming import and export. **Repository archived; development continues as [Apache Luovell](https://github.com/apache/luovell) (incubating).** |

### PDF

Creating and reading PDF.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [iText](https://github.com/itext/itext-dotnet) | 🟡 Conditional | AGPL-3.0 or commercial | 5/5 | Full PDF toolkit, including signatures and PDF/A. **Closed-source use needs the commercial license.** |
| [PDFsharp and MigraDoc](https://github.com/empira/PDFsharp) | 🟡 Conditional | AGPL-3.0 or commercial | 5/5 | Draws and edits PDFs, with a document model on top. **v6.5+ needs a paid license for closed source; 6.2.4 stays MIT.** |
| [QuestPDF](https://github.com/QuestPDF/QuestPDF) | 🟡 Conditional | Community or commercial | 5/5 | Fluent C# layout engine for documents. **Free under USD 1M revenue.** |
| [Apryse SDK](https://apryse.com/) | 🔴 Commercial | Proprietary | 4/5 | PDF viewing, editing and conversion. |
| [IronPDF](https://ironpdf.com/) | 🔴 Commercial | Proprietary | 4/5 | HTML to PDF rendering based on Chromium. |
| [PdfPig](https://github.com/UglyToad/PdfPig) | 🟢 Open source | Apache-2.0 | 4/5 | Extracts text and content from PDFs. |

### Reporting

Designing and rendering reports.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ActiveReports.NET](https://developer.mescius.com/activereportsnet) | 🔴 Commercial | Proprietary | 4/5 | Reporting suite from MESCIUS, formerly GrapeCity. |
| [DevExpress Reporting](https://www.devexpress.com/subscriptions/reporting/) | 🔴 Commercial | Proprietary | 4/5\* | Reports with web and desktop designers. |
| [FastReport Open Source](https://github.com/FastReports/FastReport) | 🔵 Open core | MIT | 4/5 | Band-based report generator. **FastReport .NET adds more exports and designers.** |
| [Stimulsoft Reports](https://www.stimulsoft.com/) | 🔴 Commercial | Proprietary | 4/5 | Reports and dashboards with embedded designers. |
| [Telerik Reporting](https://www.telerik.com/products/reporting.aspx) | 🔴 Commercial | Proprietary | 4/5\* | Report designer, viewers and REST service. |

### Images and Graphics

Processing pictures and drawing.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ImageSharp](https://github.com/SixLabors/ImageSharp) | 🟡 Conditional | Six Labors Split License | 5/5 | Fully managed image processing. **v3+ is free under USD 1M revenue and for open source; v2 stays Apache-2.0.** |
| [SkiaSharp](https://github.com/dotnet/SkiaSharp) | 🟢 Open source | MIT | 5/5 | 2D graphics based on Google's Skia. |
| [LEADTOOLS](https://www.leadtools.com/) | 🔴 Commercial | Proprietary | 4/5\* | Imaging, OCR and medical imaging toolkit. |
| [Magick.NET](https://github.com/dlemstra/Magick.NET) | 🟢 Open source | Apache-2.0 | 4/5 | ImageMagick for .NET, over 100 formats. |
| [NetVips](https://github.com/kleisauke/net-vips) | 🟢 Open source | MIT | 4/5 | Fast, low-memory processing through libvips. |
| [OpenCvSharp](https://github.com/shimat/opencvsharp) | 🟢 Open source | Apache-2.0 | 4/5 | OpenCV wrapper for computer vision. |

### Barcode and OCR

Reading and generating codes and text.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [QRCoder](https://github.com/Shane32/QRCoder) | 🟢 Open source | MIT | 5/5 | QR code generator with no dependencies. |
| [IronBarcode](https://ironsoftware.com/csharp/barcode/) | 🔴 Commercial | Proprietary | 4/5 | Barcode reading and generation. |
| [Tesseract](https://github.com/charlesw/tesseract) | 🟢 Open source | Apache-2.0 | 3/5 | Wrapper for the Tesseract OCR engine. |
| [ZXing.Net](https://github.com/micjahn/ZXing.Net) | 🟢 Open source | Apache-2.0 | 3/5 | Reads and writes many barcode formats. |

### Audio and Video

Media playback and conversion.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [FFMpegCore](https://github.com/rosenbjerg/FFMpegCore) | 🟢 Open source | MIT | 4/5 | FFmpeg and FFprobe wrapper. **FFmpeg itself is LGPL or GPL.** |
| [LibVLCSharp](https://code.videolan.org/videolan/LibVLCSharp) | 🟢 Open source | LGPL-2.1-or-later | 4/5 | Cross-platform media player based on VLC. |
| [NAudio](https://github.com/naudio/NAudio) | 🟢 Open source | MIT | 4/5 | Audio playback, recording and processing. |

### Charts

Plotting data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [LiveCharts2](https://github.com/Live-Charts/LiveCharts2) | 🟢 Open source | MIT | 4/5 | Animated charts for most .NET UI frameworks. |
| [OxyPlot](https://github.com/oxyplot/oxyplot) | 🟢 Open source | MIT | 4/5 | Cross-platform plotting. |
| [SciChart WPF](https://www.scichart.com/) | 🔴 Commercial | Proprietary | 4/5 | High-performance scientific and financial charts. |
| [ScottPlot](https://github.com/ScottPlot/ScottPlot) | 🟢 Open source | MIT | 4/5 | Interactive plots for large datasets. |
| [LightningChart .NET](https://lightningchart.com/net-charts/) | 🔴 Commercial | Proprietary | 3/5 | GPU-accelerated charts for WPF and WinForms. |

### Blazor UI Components

Component libraries for Blazor.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Ant Design Blazor](https://github.com/ant-design-blazor/ant-design-blazor) | 🟢 Open source | MIT | 4/5 | Ant Design components. |
| [Blazor Bootstrap](https://github.com/vikramlearning/blazorbootstrap) | 🟢 Open source | Apache-2.0 | 4/5 | Bootstrap 5 components. |
| [Blazorise](https://github.com/Megabit/Blazorise) | 🔴 Commercial | Blazorise license | 4/5 | Components over several CSS frameworks. **The free community license is closed to new applicants.** |
| [DevExpress Blazor](https://www.devexpress.com/blazor/) | 🔴 Commercial | Proprietary | 4/5\* | Commercial component suite. |
| [MudBlazor](https://github.com/MudBlazor/MudBlazor) | 🟢 Open source | MIT | 4/5 | Material Design components written in C#. |
| [Radzen Blazor](https://github.com/radzenhq/radzen-blazor) | 🔵 Open core | MIT | 4/5 | Large component set. **Radzen Blazor Studio and premium themes are paid.** |
| [Syncfusion Blazor](https://www.syncfusion.com/blazor-components) | 🟡 Conditional | Syncfusion license | 4/5 | Commercial component suite. **Free community license under USD 1M revenue, 5 developers and 10 employees.** |
| [Telerik UI for Blazor](https://www.telerik.com/blazor-ui) | 🔴 Commercial | Proprietary | 4/5\* | Commercial component suite. |
| [Fluent UI Blazor](https://github.com/microsoft/fluentui-blazor) | 🟢 Open source | MIT | 3/5 | Microsoft Fluent design components. |

### Desktop and Mobile UI

Building client applications.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [.NET MAUI](https://github.com/dotnet/maui) | 🟢 Open source | MIT | 4/5 | Microsoft's framework for mobile and desktop. |
| [Avalonia](https://github.com/AvaloniaUI/Avalonia) | 🔵 Open core | MIT | 4/5 | Cross-platform XAML UI with its own renderer. **Avalonia Plus tooling and Avalonia XPF are paid.** |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | 🟢 Open source | MIT | 4/5 | Source-generated MVVM helpers. |
| [MahApps.Metro](https://github.com/MahApps/MahApps.Metro) | 🟢 Open source | MIT | 4/5 | Metro-style controls for WPF. |
| [Material Design In XAML](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit) | 🟢 Open source | MIT | 4/5 | Material Design for WPF. |
| [ReactiveUI](https://github.com/reactiveui/ReactiveUI) | 🟢 Open source | MIT | 4/5 | Reactive MVVM framework. |
| [Uno Platform](https://github.com/unoplatform/uno) | 🔵 Open core | Apache-2.0 | 4/5 | WinUI API on web, mobile and desktop. **Uno Platform Studio is paid.** |
| [WPF UI](https://github.com/lepoco/wpfui) | 🟢 Open source | MIT | 4/5 | Fluent design for WPF. |
| [Photino](https://github.com/tryphotino/photino.NET) | 🟢 Open source | Apache-2.0 | 3/5 | Lightweight desktop shell using the system web view. |
| [Prism](https://github.com/PrismLibrary/Prism) | 🟡 Conditional | Community or commercial | 3/5 | Modular MVVM framework for XAML apps. **v9+ is free under USD 1M revenue or USD 3M capital, paid above.** |
| [Velopack](https://github.com/velopack/velopack) | 🟢 Open source | MIT | 3/5 | Installer and auto-update for desktop apps. |

### Command Line

Console applications.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [System.CommandLine](https://github.com/dotnet/command-line-api) | 🟢 Open source | MIT | 5/5 | Microsoft's command line parser. |
| [CliWrap](https://github.com/Tyrrrz/CliWrap) | 🟢 Open source | MIT | 4/5 | Runs external command line tools. |
| [ConsoleAppFramework](https://github.com/Cysharp/ConsoleAppFramework) | 🟢 Open source | MIT | 4/5 | Source-generated CLI framework with no dependencies. |
| [Spectre.Console](https://github.com/spectreconsole/spectre.console) | 🟢 Open source | MIT | 4/5 | Tables, progress, prompts and rich console output. |
| [Terminal.Gui](https://github.com/tui-cs/Terminal.Gui) | 🟢 Open source | MIT | 4/5 | Full terminal user interfaces. |
| [Command Line Parser](https://github.com/commandlineparser/commandline) | 🟢 Open source | MIT | 3/5 | Attribute-based argument parsing. |

### AI and Machine Learning

Models, LLMs and agents.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [OpenAI .NET](https://github.com/openai/openai-dotnet) | 🟢 Open source | MIT | 5/5 | Official client for the OpenAI API. **API usage is paid.** |
| [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) | 🟢 Open source | Apache-2.0 | 4/5 | Model Context Protocol servers and clients. |
| [Microsoft.Extensions.AI](https://github.com/dotnet/extensions) | 🟢 Open source | MIT | 4/5 | Common abstractions for chat, embeddings and tools. |
| [ML.NET](https://github.com/dotnet/machinelearning) | 🟢 Open source | MIT | 4/5 | Classic machine learning, training and inference. |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | 🟢 Open source | MIT | 4/5 | Runs ONNX models on CPU and GPU. |
| [Anthropic C# SDK](https://github.com/anthropics/anthropic-sdk-csharp) | 🟢 Open source | Apache-2.0 | 3/5 | Official client for the Claude API. **API usage is paid.** |
| [LLamaSharp](https://github.com/SciSharp/LLamaSharp) | 🟢 Open source | MIT | 3/5 | Runs GGUF models in process through llama.cpp. |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | 🟢 Open source | MIT | 3/5 | Agents and multi-agent workflows. |
| [OllamaSharp](https://github.com/awaescher/OllamaSharp) | 🟢 Open source | MIT | 3/5 | Client for local models served by Ollama. |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟢 Open source | MIT | 3/5 | LLM orchestration with plugins and vector stores. |
| [TorchSharp](https://github.com/dotnet/TorchSharp) | 🟢 Open source | MIT | 3/5 | .NET bindings for the PyTorch engine. |

### Search

Full-text search.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Elasticsearch .NET Client](https://github.com/elastic/elasticsearch-net) | 🟢 Open source | Apache-2.0 | 5/5 | Official Elasticsearch client. |
| [Lucene.NET](https://github.com/apache/lucenenet) | 🟢 Open source | Apache-2.0 | 5/5 | Embedded search engine, port of Apache Lucene. |
| [Meilisearch .NET](https://github.com/meilisearch/meilisearch-dotnet) | 🟢 Open source | MIT | 3/5 | Client for Meilisearch. |
| [OpenSearch .NET Client](https://github.com/opensearch-project/opensearch-net) | 🟢 Open source | Apache-2.0 | 3/5 | Official OpenSearch client. |

### Email, SMS and Notifications

Reaching users.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [MailKit](https://github.com/jstedfast/MailKit) | 🟢 Open source | MIT | 5/5 | SMTP, IMAP and POP3 client. |
| [Twilio C#](https://github.com/twilio/twilio-csharp) | 🟢 Open source | MIT | 5/5 | Client for SMS, voice and more. **The service is commercial.** |
| [FluentEmail](https://github.com/lukencode/FluentEmail) | 🟢 Open source | MIT | 3/5 | Fluent email composition with templates and senders. |
| [SendGrid C#](https://github.com/sendgrid/sendgrid-csharp) | 🟢 Open source | MIT | 3/5 | Client for the SendGrid email service. **The service is commercial.** |

### Files, Storage and Networking

Blob storage, FTP and SSH.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [FluentFTP](https://github.com/robinrodricks/FluentFTP) | 🟢 Open source | MIT | 5/5 | FTP and FTPS client. |
| [SSH.NET](https://github.com/sshnet/SSH.NET) | 🟢 Open source | MIT | 5/5 | SSH and SFTP client. |
| [FluentStorage](https://github.com/robinrodricks/FluentStorage) | 🟢 Open source | MIT | 4/5 | One API over cloud and local storage. |
| [Rebex Total Pack](https://www.rebex.net/) | 🔴 Commercial | Proprietary | 4/5 | SFTP, FTP, mail and other protocol components. |
| [SharpCompress](https://github.com/adamhathcock/sharpcompress) | 🟢 Open source | MIT | 4/5 | Many archive formats, including Rar and 7Zip reading. |
| [tusdotnet](https://github.com/tusdotnet/tusdotnet) | 🟢 Open source | MIT | 4/5 | Resumable file uploads using the tus protocol. |
| [MinIO .NET SDK](https://github.com/minio/minio-dotnet) | 🟢 Open source | Apache-2.0 | 3/5 | Client for MinIO and S3-compatible storage. |
| [SharpZipLib](https://github.com/icsharpcode/SharpZipLib) | 🟢 Open source | MIT | 3/5 | Zip, GZip, Tar and BZip2. |

### Templates, HTML and Markdown

Generating and parsing markup.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [AngleSharp](https://github.com/AngleSharp/AngleSharp) | 🟢 Open source | MIT | 5/5 | Standards-based HTML5 parser and DOM. |
| [Fluid](https://github.com/sebastienros/fluid) | 🟢 Open source | MIT | 5/5 | Liquid templates, safe for user input. |
| [Handlebars.Net](https://github.com/Handlebars-Net/Handlebars.Net) | 🟢 Open source | MIT | 5/5 | Handlebars templates. |
| [Html Agility Pack](https://github.com/zzzprojects/html-agility-pack) | 🟢 Open source | MIT | 5/5 | Tolerant HTML parser with XPath. |
| [Markdig](https://github.com/xoofx/markdig) | 🟢 Open source | BSD-2-Clause | 5/5 | Extensible CommonMark processor. |
| [Scriban](https://github.com/scriban/scriban) | 🟢 Open source | BSD-2-Clause | 5/5 | Fast text templating with Liquid compatibility. |

### CMS and E-commerce

Content, shops and payments.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Stripe.net](https://github.com/stripe/stripe-dotnet) | 🟢 Open source | Apache-2.0 | 5/5 | Client for Stripe payments. **Transactions are charged by Stripe.** |
| [Kentico Xperience](https://www.kentico.com/) | 🔴 Commercial | Proprietary | 4/5\* | Digital experience platform. |
| [nopCommerce](https://github.com/nopSolutions/nopCommerce) | 🟡 Conditional | NPL (AGPL-3.0 plus attribution), or commercial | 4/5\* | Full e-commerce platform. **Commercial license for embedding in closed-source products.** |
| [Optimizely CMS](https://www.optimizely.com/products/content-management/) | 🔴 Commercial | Proprietary | 4/5\* | Enterprise CMS, formerly Episerver. |
| [Piranha CMS](https://github.com/PiranhaCMS/piranha.core) | 🟢 Open source | MIT | 4/5 | Lightweight CMS for ASP.NET Core. |
| [Smartstore](https://github.com/smartstore/Smartstore) | 🟢 Open source | AGPL-3.0 | 4/5\* | Modular e-commerce platform. |
| [Umbraco](https://github.com/umbraco/Umbraco-CMS) | 🔵 Open core | MIT | 4/5 | Popular .NET CMS. **Paid add-ons and cloud hosting.** |

### Localization and Text

Language and human-readable output.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Humanizer](https://github.com/Humanizr/Humanizer) | 🟢 Open source | MIT | 5/5 | Turns dates, numbers and identifiers into readable text. |
| [SmartFormat](https://github.com/axuno/SmartFormat) | 🟢 Open source | MIT | 4/5 | String formatting with pluralization and lists. |

### Functional and Domain Primitives

Results, unions and value objects.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [LanguageExt](https://github.com/louthy/language-ext) | 🟢 Open source | MIT | 5/5 | Functional programming toolkit. |
| [CSharpFunctionalExtensions](https://github.com/vkhorikov/CSharpFunctionalExtensions) | 🟢 Open source | MIT | 4/5 | Result, Maybe and value objects. |
| [Vogen](https://github.com/SteveDunn/Vogen) | 🟢 Open source | Apache-2.0 | 4/5 | Source-generated value objects. |
| [ErrorOr](https://github.com/error-or/error-or) | 🟢 Open source | MIT | 3/5 | Discriminated union of a value or errors. |
| [FluentResults](https://github.com/altmann/FluentResults) | 🟢 Open source | MIT | 3/5 | Result objects carrying multiple errors. |
| [OneOf](https://github.com/mcintyre321/OneOf) | 🟢 Open source | MIT | 3/5 | Discriminated unions. |

### Date, Math and Geospatial

Specialized data types.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Noda Time](https://github.com/nodatime/nodatime) | 🟢 Open source | Apache-2.0 | 5/5 | Clearer date and time types. |
| [Math.NET Numerics](https://github.com/mathnet/mathnet-numerics) | 🟢 Open source | MIT | 4/5 | Linear algebra, statistics and numerics. |
| [NetTopologySuite](https://github.com/NetTopologySuite/NetTopologySuite) | 🟢 Open source | BSD-3-Clause | 4/5 | Geometry and spatial operations. |
| [UnitsNet](https://github.com/angularsen/UnitsNet) | 🟢 Open source | MIT-0 | 4/5 | Strongly typed units of measurement. |

### Metaprogramming and AOP

Generating and weaving code.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Castle DynamicProxy](https://github.com/castleproject/Core) | 🟢 Open source | Apache-2.0 | 4/5 | Run-time proxies used by most mocking libraries. |
| [Fody](https://github.com/Fody/Fody) | 🟢 Open source | MIT | 4/5 | IL weaving with many add-ins. **Maintainers expect users to become patrons, on an honesty basis.** |
| [Harmony](https://github.com/pardeike/Harmony) | 🟢 Open source | MIT | 4/5 | Patches methods at run time. |
| [PostSharp](https://www.postsharp.net/) | 🟡 Conditional | Proprietary | 4/5 | Aspect weaving into compiled assemblies. **Community license for individuals and some other uses.** |
| [Metalama](https://github.com/metalama/Metalama) | 🔵 Open core | MIT (core) | 3/5 | Compile-time aspects and architecture validation. **Some extensions and IDE tooling are proprietary.** |

### Unit Testing

Frameworks, assertions, mocks and test data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [AutoFixture](https://github.com/AutoFixture/AutoFixture) | 🟢 Open source | MIT | 5/5 | Generates test data automatically. |
| [FakeItEasy](https://github.com/FakeItEasy/FakeItEasy) | 🟢 Open source | MIT | 5/5 | Mocking with a discoverable API. |
| [FluentAssertions](https://github.com/fluentassertions/fluentassertions) | 🟡 Conditional | Xceed license | 5/5 | Readable assertions. **v8+ needs a paid license for commercial use; v7 stays Apache-2.0.** |
| [Moq](https://github.com/devlooped/moq) | 🟢 Open source | BSD-3-Clause | 5/5 | Lambda-based mocking. |
| [MSTest](https://github.com/microsoft/testfx) | 🟢 Open source | MIT | 5/5 | Microsoft's test framework. |
| [NSubstitute](https://github.com/nsubstitute/NSubstitute) | 🟢 Open source | BSD-3-Clause | 5/5 | Mocking with concise syntax. |
| [NUnit](https://github.com/nunit/nunit) | 🟢 Open source | MIT | 5/5 | Mature test framework with rich constraints. |
| [Shouldly](https://github.com/shouldly/shouldly) | 🟢 Open source | BSD-3-Clause | 5/5 | Assertions with helpful failure messages. |
| [Verify](https://github.com/VerifyTests/Verify) | 🟡 Conditional | MIT (source), fee EULA (packages) | 5/5 | Snapshot testing. **v33+ official packages carry a maintenance fee from USD 10k revenue.** |
| [xUnit.net](https://github.com/xunit/xunit) | 🟢 Open source | Apache-2.0 | 5/5 | Widely used test framework. |
| [Bogus](https://github.com/bchavez/Bogus) | 🔵 Open core | MIT | 4/5 | Realistic fake data. **Premium extensions are paid.** |
| [FsCheck](https://github.com/fscheck/FsCheck) | 🟢 Open source | BSD-3-Clause | 4/5 | Property-based testing. |
| [Telerik JustMock](https://www.telerik.com/products/mocking.aspx) | 🔴 Commercial | Proprietary | 4/5 | Mocks static, sealed and non-virtual members. **JustMock Lite is free.** |
| [Typemock Isolator](https://www.typemock.com/) | 🔴 Commercial | Proprietary | 4/5 | Mocks legacy and static code. |
| [AwesomeAssertions](https://github.com/AwesomeAssertions/AwesomeAssertions) | 🟢 Open source | Apache-2.0 | 3/5 | Community fork of FluentAssertions. |
| [TUnit](https://github.com/thomhurst/TUnit) | 🟢 Open source | MIT | 3/5 | Source-generated framework with parallel tests by default. |

### Integration, UI and Load Testing

Testing the running system.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Playwright .NET](https://github.com/microsoft/playwright-dotnet) | 🟢 Open source | MIT | 5/5 | Browser automation for Chromium, Firefox and WebKit. |
| [Reqnroll](https://github.com/reqnroll/Reqnroll) | 🟢 Open source | BSD-3-Clause | 5/5 | BDD with Gherkin, community fork of SpecFlow. |
| [Selenium WebDriver](https://github.com/SeleniumHQ/selenium) | 🟢 Open source | Apache-2.0 | 5/5 | Browser automation through WebDriver. |
| [Testcontainers](https://github.com/testcontainers/testcontainers-dotnet) | 🟢 Open source | MIT | 5/5 | Disposable Docker containers for tests. |
| [WireMock.Net](https://github.com/wiremock/WireMock.Net) | 🟢 Open source | Apache-2.0 | 5/5 | Stubs HTTP services. |
| [Alba](https://github.com/JasperFx/alba) | 🟢 Open source | Apache-2.0 | 4/5 | Declarative ASP.NET Core endpoint tests. |
| [bUnit](https://github.com/bUnit-dev/bUnit) | 🟢 Open source | MIT | 4/5 | Tests Blazor components. |
| [NBomber](https://github.com/PragmaticFlow/NBomber) | 🟡 Conditional | NBomber license | 4/5 | Load testing written in C# or F#. **Free for personal and academic use.** |
| [PuppeteerSharp](https://github.com/hardkoded/puppeteer-sharp) | 🟢 Open source | MIT | 4/5 | Port of Puppeteer for headless Chrome. |
| [Respawn](https://github.com/jbogard/Respawn) | 🟢 Open source | Apache-2.0 | 3/5 | Resets a database between tests. |

### Code Quality and Performance

Analyzers, architecture tests and benchmarks.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Coverlet](https://github.com/coverlet-coverage/coverlet) | 🟢 Open source | MIT | 5/5 | Code coverage. |
| [Roslynator](https://github.com/dotnet/roslynator) | 🟢 Open source | Apache-2.0 | 5/5 | Analyzers, refactorings and fixes. |
| [SonarAnalyzer](https://github.com/SonarSource/sonar-dotnet) | ⚪ Free, not OSS | Sonar Source-Available License | 5/5 | Bug, security and maintainability rules. **Not for building competing products; SonarQube has paid editions.** |
| [StyleCop Analyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) | 🟢 Open source | MIT | 5/5 | Style rules as Roslyn analyzers. |
| [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) | 🟢 Open source | MIT | 4/5 | Reliable micro-benchmarks. |
| [CSharpier](https://github.com/belav/csharpier) | 🟢 Open source | MIT | 4/5 | Opinionated code formatter. |
| [Meziantou.Analyzer](https://github.com/meziantou/Meziantou.Analyzer) | 🟢 Open source | MIT | 4/5 | Best-practice analyzers. |
| [NDepend](https://www.ndepend.com/) | 🔴 Commercial | Proprietary | 4/5\* | Static analysis with dependency graphs and quality gates. |
| [Stryker.NET](https://github.com/stryker-mutator/stryker-net) | 🟢 Open source | Apache-2.0 | 4/5 | Mutation testing. |
| [ArchUnitNET](https://github.com/TNG/ArchUnitNET) | 🟢 Open source | Apache-2.0 | 3/5 | Architecture rules as unit tests. |

### Build and Deployment

Automating builds.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Cake](https://github.com/cake-build/cake) | 🟢 Open source | MIT | 5/5 | Build scripts in C#. |
| [MinVer](https://github.com/adamralph/minver) | 🟢 Open source | Apache-2.0 | 4/5 | Versions projects from Git tags. |
| [WiX Toolset](https://github.com/wixtoolset/wix) | 🟡 Conditional | MS-RL (source), fee EULA (packages) | 4/5 | Builds Windows installers. **Official releases carry a maintenance fee from USD 10k revenue.** |
| [NUKE](https://github.com/nuke-build/nuke) | 🟢 Open source | MIT | 3/5 | Build automation as a C# console project. |
