# Java Upgrade & Modernization Demo: AWS to Azure Migration

This demo project showcases a complete modernization journey for a Java application:

## Demo Objectives

1. **Java Upgrade**: Migrate from Java 8 to Java 21
2. **Cloud Migration**: Transition from AWS services to Azure services
3. **SDK Modernization**: Replace AWS SDK implementations with Azure SDK equivalents
4. **Authentication Modernization**: Migrate from password-based authentication to Azure Managed Identity

## Project Overview

Asset Manager is a sample application that manages image assets in cloud storage, demonstrating real-world patterns for cloud service migration and Java modernization.

## AWS to Azure Service Mapping

This demo demonstrates migrating from AWS services to their Azure equivalents:

| AWS Service | Azure Service | Purpose | Authentication Migration |
|-------------|---------------|---------|--------------------------|
| **AWS S3** | **Azure Blob Storage** | Image storage | Access Key/Secret Key → Managed Identity |
| **RabbitMQ** | **Azure Service Bus** | Message queuing | Password → Managed Identity |
| **PostgreSQL** | **Azure Database for PostgreSQL** | Metadata storage | Password → Managed Identity |

## Current Infrastructure (AWS-based)

The project currently uses the following AWS infrastructure:
* **AWS S3** for image storage, using password-based authentication (access key/secret key)
* **RabbitMQ** for message queuing, using password-based authentication
* **PostgreSQL** database for metadata storage, using password-based authentication

**Current Java Version**: Java 8
**Current SDK**: AWS SDK for Java v2

## Current Architecture
```mermaid
flowchart TD

%% Applications
WebApp[Web Application]
Worker[Worker Service]

%% Storage Components
S3[(AWS S3)]
LocalFS[("Local File System<br/>dev only")]

%% Message Broker
RabbitMQ(RabbitMQ)

%% Database
PostgreSQL[(PostgreSQL)]

%% User
User([User])

%% User Flow
User -->|Upload Image| WebApp
User -->|View Images| WebApp

%% Web App Flows
WebApp -->|Store Original Image| S3
WebApp -->|Store Original Image| LocalFS
WebApp -->|Send Processing Message| RabbitMQ
WebApp -->|Store Metadata| PostgreSQL
WebApp -->|Retrieve Images| S3
WebApp -->|Retrieve Images| LocalFS
WebApp -->|Retrieve Metadata| PostgreSQL

%% RabbitMQ Flow
RabbitMQ -->|Push Message| Worker

%% Worker Flow
Worker -->|Download Original| S3
Worker -->|Download Original| LocalFS
Worker -->|Upload Thumbnail| S3
Worker -->|Upload Thumbnail| LocalFS
Worker -->|Store Metadata| PostgreSQL
Worker -->|Retrieve Metadata| PostgreSQL

%% Styling
classDef app fill:#90caf9,stroke:#0d47a1,color:#0d47a1
classDef storage fill:#a5d6a7,stroke:#1b5e20,color:#1b5e20
classDef broker fill:#ffcc80,stroke:#e65100,color:#e65100
classDef db fill:#ce93d8,stroke:#4a148c,color:#4a148c
classDef queue fill:#fff59d,stroke:#f57f17,color:#f57f17
classDef user fill:#ef9a9a,stroke:#b71c1c,color:#b71c1c

class WebApp,Worker app
class S3,LocalFS storage
class RabbitMQ broker
class PostgreSQL db
class Queue,RetryQueue queue
class User user
```
Password-based authentication

## Target Infrastructure (Azure-based)

After migration, the project will use the following Azure services:
* **Azure Blob Storage** for image storage, using managed identity authentication
* **Azure Service Bus** for message queuing, using managed identity authentication
* **Azure Database for PostgreSQL** for metadata storage, using managed identity authentication

**Target Java Version**: Java 21
**Target SDK**: Azure SDK for Java

### Key Implementation Changes

#### Storage Service Migration
- `software.amazon.awssdk.services.s3.S3Client` → `com.azure.storage.blob.BlobServiceClient`
- `PutObjectRequest` → `BlobClient.upload()`
- `GetObjectRequest` → `BlobClient.download()`
- `ListObjectsV2Request` → `BlobContainerClient.listBlobs()`

#### Authentication Migration
```java
// AWS: Password-based
AwsBasicCredentials.create(accessKey, secretKey)

// Azure: Managed Identity
DefaultAzureCredentialBuilder().build()
```

#### Configuration Changes
- AWS S3 bucket name → Azure Storage container name
- AWS region → Azure region
- Remove access key/secret key → Use Managed Identity

## Migrated Architecture
```mermaid
flowchart TD

%% Applications
WebApp[Web Application]
Worker[Worker Service]

%% Azure Storage Components
AzBlob[(Azure Blob Storage)]
LocalFS[("Local File System<br/>dev only")]

%% Azure Message Broker
ServiceBus(Azure Service Bus)

%% Azure Database
AzPostgreSQL[(Azure PostgreSQL)]

%% User
User([User])

%% User Flow
User -->|Upload Image| WebApp
User -->|View Images| WebApp

%% Web App Flows
WebApp -->|Store Original Image| AzBlob
WebApp -->|Store Original Image| LocalFS
WebApp -->|Send Processing Message| ServiceBus
WebApp -->|Store Metadata| AzPostgreSQL
WebApp -->|Retrieve Images| AzBlob
WebApp -->|Retrieve Images| LocalFS
WebApp -->|Retrieve Metadata| AzPostgreSQL

%% Service Bus Flow
ServiceBus -->|Push Message| Worker

%% Worker Flow
Worker -->|Download Original| AzBlob
Worker -->|Download Original| LocalFS
Worker -->|Upload Thumbnail| AzBlob
Worker -->|Upload Thumbnail| LocalFS
Worker -->|Store Metadata| AzPostgreSQL
Worker -->|Retrieve Metadata| AzPostgreSQL

%% Styling
classDef app fill:#90caf9,stroke:#0d47a1,color:#0d47a1
classDef storage fill:#68B3A1,stroke:#006064,color:#006064
classDef broker fill:#B39DDB,stroke:#4527A0,color:#4527A0
classDef db fill:#90CAF9,stroke:#1565C0,color:#1565C0
classDef queue fill:#fff59d,stroke:#f57f17,color:#f57f17
classDef user fill:#ef9a9a,stroke:#b71c1c,color:#b71c1c

class WebApp,Worker app
class AzBlob,LocalFS storage
class ServiceBus broker
class AzPostgreSQL db
class Queue,RetryQueue queue
class User user
```
Managed identity based authentication

## Demo Workflow

This demo is designed to showcase:

1. **Assessment Phase**
   - Analyze current AWS SDK usage in the codebase
   - Identify Java 8 specific code patterns
   - Map AWS services to Azure equivalents

2. **Java Upgrade Phase**
   - Upgrade from Java 8 to Java 21
   - Update Spring Boot version to 3.4.3 (compatible with Java 21)
   - Modernize Java code to use Java 21 features

3. **Azure Migration Phase**
   - Replace AWS SDK with Azure SDK
   - Implement Azure Blob Storage service (replacing S3)
   - Migrate to Azure Service Bus (replacing RabbitMQ)
   - Update authentication to use Managed Identity
   - Refactor configuration files

## Run Locally

**Prerequisites**: 
- JDK 21 (target version)
- Docker
- Maven

Run the following commands to start the apps locally. This will:
* Use local file system instead of cloud storage in dev mode
* Launch RabbitMQ and PostgreSQL using Docker

**Windows:**
```batch
cd asset-manager
scripts\start.cmd
```

**macOS/Linux:**
```sh
cd asset-manager
scripts/start.sh
```

To stop, run `stop.cmd` or `stop.sh` in the `scripts` directory.

## Project Structure

```
asset-manager-start/
├── web/                          # Web application module
│   └── src/main/java/.../
│       ├── config/
│       │   ├── AwsS3Config.java        # AWS S3 configuration (to be migrated)
│       │   └── RabbitConfig.java       # RabbitMQ configuration
│       └── service/
│           └── AwsS3Service.java       # AWS S3 service implementation (to be migrated)
├── worker/                       # Background worker module
│   └── src/main/java/.../worker/
│       └── service/
│           └── S3FileProcessingService.java  # AWS S3 processing (to be migrated)
└── pom.xml                       # Parent POM (Java 21, Spring Boot 3.4.3)
```

## Migration Checklist

- [ ] Upgrade Java version from 8 to 21
- [ ] Update dependencies to Java 21 compatible versions
- [ ] Replace AWS SDK dependencies with Azure SDK
- [ ] Migrate S3Client to BlobServiceClient
- [ ] Update storage service implementation
- [ ] Migrate authentication from access keys to Managed Identity
- [ ] Update configuration properties
- [ ] Test locally with Azure Storage Emulator/Azurite
- [ ] Deploy to Azure with Managed Identity enabled