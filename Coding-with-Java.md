[🏠 Back to HOME](https://github.com/datastaxdevs/awesome-astra/wiki)

- *Last Update `2/17/2022`* 
- This page is work in progress. Please contact [cedrickl.lunven@datastax.com](cedrickl.lunven@datastax.com) to prioritize one chapter

```mermaid
flowchart LR
    id1((This is the text in the circle))
```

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

- Driver 3.x
  - before 3.8
- Driver 4.x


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

##9 . Devops API



