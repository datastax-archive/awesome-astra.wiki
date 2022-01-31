> [🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki)
 | [Astra Reference Documentation on this topic](https://docs.datastax.com/en/astra/docs/db-multi-region.html)

## A - Overview

`AstraDB` allows you to replicate data across multiple regions to maintain data availability for multi-region application architectures. Configuring multiple regions can also satisfy data locality requirements with the added value of cost savings.

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/astra-multiregions.png?raw=true" height="400px"/>

### 🔄 Eventual Consistency

Apache Cassandra® and DataStax Astra DB follow the eventual consistency model. As a result, data written to one datacenter/region may not be immediately accessible in other datacenters/regions in the same database cluster. The time span is normally within a few minutes to fully replicate the data. However, it could take longer, and possibly span one or more days. There are several contributing factors to the latter scenario, such as the workload volume, the number of regions, the process that runs data repair operations, and network resources.

### ⚖️ Data sovereignty

Astra DB serverless replicates all data in the database to all of a database’s regions. By contrast, multiple keyspaces in Apache Cassandra® and DataStax Enterprise (DSE) allow a database to replicate some tables to a subset of regions. To achieve the same behavior as Cassandra or DSE, create a separate AstraDB instance that adheres to the necessary region restrictions. The database client will need to add a separate connection for the additional database and send queries to the appropriate connection depending on the table being queried.

### ⚠️ Limitations

- Lightweight transactions work for only a single-region datacenter.
- If you original region is disconnected, schema changes are suspended and repairs do not run. If any regions are disconnected, the writes to those regions will not be forwarded.
- While adding a new region, you cannot drop a table or keyspace and you cannot truncate a table.
- If any region is not online, you cannot truncate a table.


## B - Prerequisites

- You should have an [Astra account](http://astra.datastax.com/)

- You should have enter a **CREDIT CARD** in the system **OR/AND** get **MORE THAN 25$** in Astra Credits.

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/multi-regions-1.png?raw=true" height="400px"/>


## C - Create a new Region

### ✅ Step 1: AAA

- Select the database to show the Dashboard, select `Add Region.`

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/multi-regions-2.png?raw=true"/>

- Select your desired region from the dropdown menu of available.

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/multi-regions-3.png?raw=true"/>

You can review your selected region and its cost below the dropdown menu.

You can add only a single region at one time.

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/multi-regions-4.png?raw=true"/>

Select Add Region to add the region to your database.

After you add the new region, your new region will show up in the list of regions on your database Dashboard. Your existing region status will change to Maintenance, but will still be available for operations.

<img src="https://github.com/datastaxdevs/awesome-astra/raw/main/astra/img/multi-regions-5.png?raw=true"/>

## D - Delete a new Region

The information displayed on the Connect page for your database is region specific.

Removing a region is not reversible. Proceed with caution.

From you database Dashboard, select the overflow menu for the database you want to delete.

Select Delete.

db multiregion5
Type "delete" in the text bar.

db multiregion6
Select Delete to delete your region.

db multiregion7
Limitations
Lightweight transactions work for only a single-region datacenter.

If you original region is disconnected, schema changes are suspended and repairs do not run. If any regions are disconnected, the writes to those regions will not be forwarded.

While adding a new region, you cannot drop a table or keyspace and you cannot truncate a table.

If any region is not online, you cannot truncate a table.

Data sovereignty
Astra DB serverless replicates all data in the database to all of a database’s regions. By contrast, multiple keyspaces in Apache Cassandra® and DataStax Enterprise (DSE) allow a database to replicate some tables to a subset of regions. To achieve the same behavior as Cassandra or DSE, create a separate AstraDB instance that adheres to the necessary region restrictions. The database client will need to add a separate connection for the additional database and send queries to the appropriate connection depending on the table being queried.


### ✅ Step 2: BBB

- lorem ipsum

## D - Extra Resources

- [Walkthrough Video](https://www.youtube.com/watch?v=UMkX41Y0yZE)

[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki)