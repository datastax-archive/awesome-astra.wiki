> The Astra token creation procedure is also described in the [reference documentation](https://docs.datastax.com/en/astra/docs/obtaining-database-credentials.html)

## A - Overview

To initialize a **secured** 2-way TLS connection between clients and Astra x509 certificates are needed. The strong authentication is key for maximum security and still benefit from greatest drivers features(health-check, load-balancing, fail-over). Under the hood the protocol SNI over TCP is used to contact each node independently.

The configuration and required certificates are provided to user through a zip file called the **secure connect bundle** that can be downloaded for each **DATABASE REGION**. Meaning a database deployed across multiple regions will have one secure connect bundle per region. *(1 region = 1 underlying Apache Cassandra™ datacenter)*

<img src="https://github.com/datastaxdevs/awesome-astra/blob/main/astra/img/secureconnectbundle-doc.png?raw=true" height="300px" />

## B - Prerequisites

- You should have an [Astra account](http://astra.datastax.com/)
- You should [Create and Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)

## C - Procedure

### ✅ Step 1 : Select your database

Once signed in Astra the list of available databases is located in the menu on the left.

Select the database you want to work with by clicking on it.

<img src="https://github.com/datastaxdevs/awesome-astra/blob/main/astra/img/secureconnectbundle-db.png?raw=true" />

### ✅ Step 2 : Download the ZIP

- Click on the TAB `CONNECT` or the big blue button `[CONNECT]` on the top right hand corner.

- On this screen look for `Connect using a driver`. You can pick any of the options `Node.js` (`javascript`), `Python` or `Java`. IT WILL BE THE SAME FILE.

- Click on `Download Bundle` and eventually select the region you want to use

<img src="https://github.com/datastaxdevs/awesome-astra/blob/main/astra/img/secureconnectbundle-regions.png?raw=true" />

- Click on `Secure Connect Bundle` to be able to copy the link locally.

<img src="https://github.com/datastaxdevs/awesome-astra/blob/main/astra/img/secureconnectbundle1.png?raw=true" />

## D - Extra Resources

- Video on [How to use the Secure Connect Bundle](https://www.youtube.com/watch?v=PNQM-Bsyibg&list=PL2g2h-wyI4SpWK1G3UaxXhzZc6aUFXbvL&index=7)
