[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki) | *Written by **Cedrick Lunven**, Last Update `3/11/2022`* 

### Working with Spring

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/_img/tile-spring.png?raw=true" align="left" height="180px"/>

Spring makes programming Java quicker, easier, and safer for everybody. Spring’s focus on speed, simplicity, and productivity has made it the world's most popular Java framework.. To get more information regarding the framework visit the reference [Spring.io](spring.io).

Spring applications are packaged as standalone using [`Spring Boot`](https://spring.io/projects/spring-boot). To add capabilities to applications multiple `starters` are provided by Spring. In the current page we will details which are the starters needed to interact Astra interfaces. Datastax team also implemented a dedicated `astra-spring-boot-starter` to help you with the boiler plate code.

## Astra Spring Boot Starter

#### ℹ️ Overview

**The Astra Spring Boot Starter** once imported in a Spring Boot application, will configure both Astra SDK and Spring Data Cassandra to work with AstraDB. Configuration keys are read in `application.yaml` like any spring applications with a dedicated prefix `astra`. 

The starter will initialize any beans you would need (`AstraClient`, `CqlSession`, `StargateClient`) to use all interfaces exposes by Astra. Not all are activated by default, you want to initialize only what you need.

![pic](https://github.com/datastax/astra-sdk-java/raw/main/docs/img/quickstart-spring.png?raw=true)

#### 📦. Prerequisites [ASTRA]

- You should have an [Astra account](http://astra.datastax.com/)
- You should [Create and Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)
- You should [Have an Astra Token](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token)
- You should [Download your Secure bundle](https://github.com/datastaxdevs/awesome-astra/wiki/Download-the-secure-connect-bundle)

#### 📦. Prerequisites [Development Environment]

- You should install **Java Development Kit (JDK) 8**: Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit**, Validate your installation with

```bash
java --version
```

- You should install **Apache Maven**: Use the [reference documentation](https://maven.apache.org/install.html) and validate your installation with

```bash
mvn -version
```

#### 📦. Setup Project

- Create your project with Spring Initializr

To create a spring boot project, the go to is Spring Initializr available here [start.spring.io](start.spring.io). There you define the dependencies you need and configuration values. We did the work for you, simply use this [TEMPLATE LINK](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.5.6&packaging=jar&jvmVersion=1.8&groupId=com.datastax.tutorial&artifactId=sdk-quickstart-spring&name=sdk-quickstart-spring&description=Use%20Astra%20Spring%20Boot%20Starter&packageName=com.datastax.tutorial&dependencies=web,data-cassandra)

|Property| Value|
|:--------------:|:--------------:|
|**groupId**| `com.datastax.tutorial` |
|**artifactId**| `sdk-quickstart-spring` |
|**dependencies**| `Spring Web` and `Spring Data for Cassandra` |

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/spring-initializr.png?raw=true" />



## Spring Data Cassandra

### Overview

- Spring data
- Spring data cassandra
- Leveraging java drivers
- 10 pitfalls of Spring Data Cassandra


- [Guide](https://spring.io/guides/gs/accessing-data-cassandra/)
```
TODO
```

### Spring Boot 1x and Spring Data 2x

- Working with 3.x driver
- 3.8 is required
- how to enforce version
- compatibility table

```
TODO
```

- https://github.com/mborges-pivotal/astra-springboot154

### Spring Boot 2x and Spring Data 3x (recommended)

- Working with 4.x drivers
- CqlSession Customizer
- Create your own Cql Session

```
TODO
```

## Spring and Rest Apis

### Spring Web (Rest Template)

```
TODO
```

### Spring Webflux (Webclient)

```
TODO
```


## Spring Cloud and Astra

```
TODO
```

## Spring Batch and Astra

```
TODO
```
