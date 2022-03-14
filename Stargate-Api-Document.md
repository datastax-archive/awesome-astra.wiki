[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki) | *Written by **Cedrick Lunven**, Last Update `3/14/2022`* 

<details>
<summary><b> 📖 Reference Documentations</b></summary>
<ol>
<li><a href="https://stargate.io/2020/10/19/the-stargate-cassandra-documents-api.html">Document API reference Blogpost</a>
<li><a href="https://stargate.io/2021/04/05/the-stargate-documents-api-storage-mechanisms-search-filters-and-performance-improvements.html">Design Improvements in 2021</a>
<li><a href="https://stargate.io/docs/stargate/1.0/quickstart/quick_start-document.html">QuickStart</a>
</ol>
</details>

## Overview

The document Api is an abstraction on top of Apache Cassandra to allow document-oriented accesses. The algorithm used is called ***document shredding*** and optimized to limit tombstones on edits and deletes.
 
- You would work with JSON document with no validation.

- You can search on any field thanks to the support out of the box of the secondary index `SAI`

- Data is stored in `collections`, that would create a technical table under the hood not mean to be queried through CQL

```sql
create table <collection_name> (
  key text,
  p0 text,
  … p[N] text,
  bool_value boolean,
  txt_value text,
  dbl_value double, 
  leaf text
)
```

A json like `{"a": { "b": 1 }, "c": 2}` will be stored like
| key | p0      | p1 | dbl_value |
|:--------------:|:--------------:|:-----------|:-----------|
| {docid} | `a` | `b` | `1` |
| {docid} | `c` | *null* | `2` |

This also work with arrays `{"a": { "b": 1 }, "c": [{"d": 2}]}`

| key | p0      | p1 | p2 | dbl_value |
|:--------------:|:--------------:|:-----------|:-----------|:-----------|
| {docid} | `a` | `b` | *null* | `1` |
| {docid} | `c` | `[0]` | `d` | `2` |


> ⚠️ **Limitations:** As of today there are no aggregations nor sorting available in the Document Api.

## Working with Postman

#### 📦. Prerequisites [ASTRA]

- You should have an [Astra account](http://astra.datastax.com/)
- You should [Create and Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)
- You should [Have an Astra Token](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token)

#### 📦. Prerequisites [Development Environment]

- You should install **[Postman](https://www.postman.com/downloads/)** to import some collections we provided.

#### 📦. Setup Postman

- Import the environment File `PostmanCollection_Astra_DocumentApi_Configuration.json` in postman

- Edit the Values 
```
databaseId=
databaseRegion=
token=
```

- Import the Document Api Collection `PostmanCollection_Astra_DocumentApi.json` in postman.


## Working with CURL

#### 📦. Prerequisites [ASTRA]

- You should have an [Astra account](http://astra.datastax.com/)
- You should [Create and Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)
- You should [Have an Astra Token](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token)

#### 📦. Prerequisites [Development Environment]

- Working with CURL:You should have **curl** commands available either installing following steps [here](https://curl.se/download.html) or 

```bash
curl --version
```

## Working with Swagger






