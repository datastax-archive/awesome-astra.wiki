[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki) | *Written by **Cedrick Lunven**, Last Update `2/17/2022`* 

## ⚔️ Choose your interface
<img src="https://raw.githubusercontent.com/datastaxdevs/awesome-astra/main/java/interfaces2.png" align="right" height="250px"/>

### [DATABASE (Apache Cassandra™)](#)

| Interface      |Description|
|:--------------:|:-----------|
| ![cql](https://dabuttonfactory.com/button.png?t=Cassandra+Drivers+CQL&f=Open+Sans-Bold&ts=14&tc=fff&hp=15&vp=15&w=200&h=50&c=11&bgt=pyramid&bgc=eb6c34&ebgc=77440e&bs=1&bc=f90) | Main connection to Cassandra|
| ![cql](https://dabuttonfactory.com/button.png?t=Rest+apis&f=Open+Sans-Bold&ts=14&tc=fff&hp=15&vp=15&w=200&h=50&c=11&bgt=pyramid&bgc=eb6c34&ebgc=77440e&bs=1&bc=f90) |*CQL exposes as stateless rest resources (Stargate)* |
| ![cql](https://dabuttonfactory.com/button.png?t=Document+apis&f=Open+Sans-Bold&ts=14&tc=fff&hp=15&vp=15&w=200&h=50&c=11&bgt=pyramid&bgc=eb6c34&ebgc=77440e&bs=1&bc=f90) |*Use Cassandra as a Document DB (Stargate)* |
| ![cql](https://dabuttonfactory.com/button.png?t=GRAPHQL+Apis&f=Open+Sans-Bold&ts=14&tc=fff&hp=15&vp=15&w=200&h=50&c=11&bgt=pyramid&bgc=eb6c34&ebgc=77440e&bs=1&bc=f90) |*Create tables and use generated CRUD (Stargate)*|
| ![cql](https://dabuttonfactory.com/button.png?t=gRPC+Apis&f=Open+Sans-Bold&ts=14&tc=fff&hp=15&vp=15&w=200&h=50&c=11&bgt=pyramid&bgc=eb6c34&ebgc=77440e&bs=1&bc=f90) |*CQL exposes through serialized protobuf (Stargate)*|

### STREAMING (Apache Pulsar™)
- **[{Pulsar Client} ](#)**: *Create Producer, Consumers, Subscriptions..*
- **[{Pulsar Admin}](#)**: *Administrate your Pulsar cluster*

### CORE PLATFORM
- **[{Devops API}](#)"**: *Rest Apis to automate deployments* 

## CQL Cassandra Drivers

ℹ️  *Drivers reference documentation can be found [HERE](https://docs.datastax.com/en/developer/java-driver/4.13/), in this page we focused on connectivity with AstraDB.*

### ✅ Driver version 3.x

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.cassandra/cassandra-driver-mapping/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.cassandra/cassandra-driver-mapping/)

#### 📦 Prerequisites: Java Development Kit (JDK) 8
- Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit**, Validate your installation with

```bash
java --version
```

#### Project Setup

- Update your `pom.xml` file with 

```xml
<dependency>
  <groupId>com.datastax.cassandra</groupId>
  <artifactId>cassandra-driver-core</artifactId>
  <version>3.8</version>
</dependency>
<dependency>
  <groupId>com.datastax.cassandra</groupId>
  <artifactId>cassandra-driver-mapping</artifactId>
  <version>3.8</version>
</dependency>
<dependency>
  <groupId>com.datastax.cassandra</groupId>
  <artifactId>cassandra-driver-extras</artifactId>
  <version>3.8</version>
</dependency>
```


#### Sample Code

```java
File cloudSecureConnectBundleFile = new File("/tmp/secure-connect.zip");
try(Cluster cluster = Cluster.builder()
  .withCloudSecureConnectBundle(cloudSecureConnectBundleFile)
  .withCredentials("token", "AstraCS:.....")
  .build() ) {
 Session session = cluster.connect("myKeyspace");
 LOGGER.info("[OK] Welcome to ASTRA. Connected to Keyspace {}", session.getLoggedKeyspace());
}
```


### ✅ Working with Driver 4.x

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.oss/java-driver-core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.oss/java-driver-core)


## 3. Stargate REST Api

- Principles
- Limitations
- Authentication
- Samples
  - List keyspaces
  - Create Table
  - Insert data
  - Select
  - delete

## 4. Stargate Document Api

- Principle (document shredding)
- Authentication
- Limitations
- Samples
  - List namespaces
  - Create collection
  - Insert data
  - Select
  - delete

## 5. Stargate GraphQL

### 5.1 Cql First
- Principle
- Authentication
- Samples (with JDK11 httpClient)
  - List keyspaces
  - Create Table
  - Insert data
  - Select
  - delete

## 6. Stargate gRPC

## 7. Pulsar Client

## 8. Pulsar Admin

## 9 . Devops API



