[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki)

> This guide was built base on the [Micronaut Cassandra Guide](https://micronaut-projects.github.io/micronaut-cassandra/latest/guide/)

- *Last Update `2/10/2021`* 
- *This article was written by **Cedrick Lunven***

**📋 On this page**
- [A - Overview](#a---overview)
- [B - Prerequisites](#b---prerequisites)
- [C - Configuration](#c---configuration)

## A - Overview

Micronaut is a modern, JVM-based, full stack Java framework designed for building modular, easily testable JVM applications with support for Java, Kotlin, and Groovy. Micronaut is developed by the creators of the Grails framework and takes inspiration from lessons learnt over the years building real-world applications from monoliths to microservices using Spring, Spring Boot and Grails. For more information refer to the [user guide](https://docs.micronaut.io/latest/guide/)

The [micronaut-cassandra](https://micronaut-projects.github.io/micronaut-cassandra/latest/guide/) module includes support for integrating Micronaut services with Cassandra.

## B - Prerequisites

- You should have an [Astra account](http://astra.datastax.com/)
- You should [Create and Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)
- You should [Have an Astra Token](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token)
- You should [Download your Secure bundle](https://github.com/datastaxdevs/awesome-astra/wiki/Download-the-secure-connect-bundle)
- You should install a `Java JDK 1.8+` and [Apache Maven](https://maven.apache.org/)

## C - Configuration

- Micronaut Cassandra configuration using 3x
- Micronaut Cassandra using 4x, the latest

- [Working Sample](https://github.com/clun/astra-native-java/tree/main/astra-todo-micronaut)

- [Micronaut Cassandra documentation](https://micronaut-projects.github.io/micronaut-cassandra/latest/guide/)


## Sample `pom.xml`

```xml
<dependency>
      <groupId>io.micronaut.cassandra</groupId>
      <artifactId>micronaut-cassandra</artifactId>
      <scope>compile</scope>
</dependency>
```

## Sample Configuration File

```yaml
# Astra
cassandra:
  default:
    basic:
      request:
        timeout: 5 seconds
        consistency: LOCAL_QUORUM
        page-size: 5000
      session-keyspace: native_java
      cloud:
        secure-connect-bundle: /Users/cedricklunven/Downloads/secure-connect-workshops.zip
    advanced:
      auth-provider:
        class: PlainTextAuthProvider
        username: token
        password: YOUR_TOKEN
      connection:
        init-query-timeout: 10 seconds          
        set-keyspace-timeout: 10 seconds
      control-connection.timeout: 10 seconds
```

## Sample Code intialize

```java
@Singleton
public class TodoApplicationStartup  implements ApplicationEventListener<ServiceReadyEvent> {

    /** Logger for the class. */
    private static final Logger LOGGER = LoggerFactory.getLogger(TodoApplicationStartup.class);
    
    @Property(name = "todo.cassandra.create_schema", defaultValue="false")
    private boolean createTable;
    
    @Inject 
    private CqlSession cqlSession;
    
    /** {@inheritDoc} */
    @Override
    public void onApplicationEvent(final ServiceReadyEvent event) {
        LOGGER.info("Startup Initialization");
        if (createTable) {
            TodoServiceCassandraCql.createTableTodo(cqlSession);
            LOGGER.info("+ Table TodoItems created if needed.");
        }
        LOGGER.info("[OK]");
```        


