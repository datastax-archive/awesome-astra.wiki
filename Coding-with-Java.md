[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki) | *Written by **Cedrick Lunven**, Last Update `2/17/2022`* 

- ⚠️ This page is work in progress. Please contact [cedrickl.lunven@datastax.com](cedrickl.lunven@datastax.com) to prioritize one chapter

## Table of Content
<img src="https://raw.githubusercontent.com/datastaxdevs/awesome-astra/main/java/interfaces2.png" align="right" height="300px"/>

1. [Overview](#)
2. [Cassandra Drivers (cql)](#)
3. [Stargate REST Api](#)
4. [Stargate Document Api](#)
5. [Stargate GraphQL](#)
6. [Stargate gRPC](#)
7. [Pulsar Client](#)
8. [Pulsar Admin](#)
9. [Devops API](#)

## 1 - Overview

Astra offers a lot of different interfaces. For each of those you can connect with Java on multiple ways. We have organized this page per interface.

This page will cover different ways to connect to Astra using the Java language. First, please be aware that all techniques and codes shown on this page have been implemented for you in a dedicated Software Development Kit documented [here](https://github.com/datastax/astra-sdk-java/wiki).

Finally, you can navigate the wiki and find dedicated pages for frameworks like `Spring`, `Micronaut` or `Quarkus`.

## 2. Cassandra Drivers (cql)

### ✅ Working with Driver 3.x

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



