
## Overview

- Rational
- Stargate reference documentations
- way to use it in standalone way

## Prerequisite

- Astra instance
- Token creation

## How to

- Swagger access
- Walkthrough 10 operations through swagger

## 4. Use REST API

This walkthrough has been realized using the [REST API Quick Start](https://stargate.io/docs/stargate/0.1/quickstart/quick_start-rest.html). Here we will the the [DATA](http://localhost:8082/swagger-ui/#/data) or SwaggerUI

![image](pics/swagger-general.png?raw=true)

#### ✅ a. List keyspaces

- `GET: /v2/schemas/keyspaces`
 
![image](pics/swagger-list-keyspace.png?raw=true)

- Click `Try it out`
- Provide your token in the field `X-Cassandra-Token`
- Click on `Execute`


#### ✅ b. List Tables

- `GET /v2/schemas/keyspaces/{keyspaceName}/tables`

![image](pics/swagger-list-tables.png?raw=true)

- Click `Try it out`
- Provide your token in the field `X-Cassandra-Token`
- keyspace: `ks1`
- Click on `Execute`


#### ✅ c. List Types

- `GET /v2/schemas/keyspaces/{keyspaceName}/types`

![image](pics/swagger-list-types.png?raw=true)

- Click `Try it out`
- X-Cassandra-Token: `<your_token>`
- keyspace: `ks1`
- Click on `Execute`

#### ✅ d. Create a Table

- `POST /v2/schemas/keyspaces/{keyspaceName}/tables`

![image](pics/swagger-create-table.png?raw=true)

- Click `Try it out`
- X-Cassandra-Token: `<your_token>`
- keyspace: `ks1`
- Data
```json
{
  "name": "users",
  "columnDefinitions":
    [
        {
        "name": "firstname",
        "typeDefinition": "text"
      },
        {
        "name": "lastname",
        "typeDefinition": "text"
      },
      {
        "name": "email",
        "typeDefinition": "text"
      },
        {
        "name": "color",
        "typeDefinition": "text"
      }
    ],
  "primaryKey":
    {
      "partitionKey": ["firstname"],
      "clusteringKey": ["lastname"]
    },
  "tableOptions":
    {
      "defaultTimeToLive": 0,
      "clusteringExpression":
        [{ "column": "lastname", "order": "ASC" }]
    }
}
```

**👁️ Expected output**

```json
{
  "name": "users"
}
```

#### ✅ e. Insert Rows

*Notice than for the DML you move to `DATA`. Make sure you are using url with `V2`, `V1` would also work but this is NOT the same payload.* 

- `POST /v2/keyspaces/{keyspaceName}/{tableName}`

![image](pics/swagger-addrows.png?raw=true)

- X-Cassandra-Token: `<your_token>`
- keyspaceName: `ks1`
- tableName: `users`
- Data
```json
{   
    "firstname": "Cedrick",
    "lastname": "Lunven",
    "email": "c.lunven@gmail.com",
    "color": "blue"
}
```

You can note that the output code is `201` and return your primary key `{ "firstname": "Cedrick","lastname": "Lunven" }

- You can add a second record changing only the payload
```json
{
    "firstname": "David",
    "lastname": "Gilardi",
    "email": "d.gilardi@gmail.com",
    "color": "blue"
}
```

- Add a third
```json
{
    "firstname": "Kirsten",
    "lastname": "Hunter",
    "email": "k.hunter@gmail.com",
    "color": "pink"
}
```

#### ✅ f. Read multiple rows

- `GET /v2/keyspaces/{keyspaceName}/{tableName}/rows`
![image](pics/swagger-listrows.png?raw=true)

- X-Cassandra-Token: `<your_token>`
- keyspaceName: `ks1`
- tableName: `users`
- Click Execute

- Notice how now you can only limited return fields

- fields: `firstname, lastname`

#### ✅ g. Read a single partition

- `GET /v2/keyspaces/{keyspaceName}/{tableName}/{primaryKey}`

![image](pics/swagger-readrows.png?raw=true)

- X-Cassandra-Token: `<your_token>`
- keyspaceName: `ks1`
- tableName: `users`
- primaryKey; 'Cedrick`
- Click Execute

```diff
- Important: The Swagger user interface is limited as of now and you cannot test a composite key (here adding Lunven). This is a bug in the UI not the API.
```

#### ✅ h. Delete a row

- `DELETE /v2/keyspaces/{keyspaceName}/{tableName}/{primaryKey}`

![image](pics/swagger-deleterows.png?raw=true)

- X-Cassandra-Token: `<your_token>`
- keyspaceName: `ks1`
- tableName: `users`
- primaryKey; 'Cedrick`
- Click Execute

#### ✅ i. Searches

- `GET /v2/keyspaces/{keyspaceName}/{tableName}`

![image](pics/swagger-searchrows.png?raw=true)

- X-Cassandra-Token: `<your_token>`
- keyspaceName: `ks1`
- tableName: `users`
- whereClause; '{"firstname": {"$eq":"David"}}`
- Click Execute

I let you try with `{"lastname": {"$eq":"Gilardi"}}`.. expected right ?


## Extra Resource

- Provide the Postman collections
- What's next (using HTTP Clients or SDK)

