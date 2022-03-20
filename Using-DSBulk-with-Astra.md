# Using DataStax Bulk Loader (DSBulk) with Astra DB

[🏠 Back to home](https://github.com/datastaxdevs/awesome-astra/wiki) | Written by **Cédrick Lunven** and **Artem Chebotko** 

> [Reference documentation for DSBulk](https://docs.datastax.com/en/dsbulk/doc/)

> [Reference documentation for DSBulk with Astra DB](https://docs.datastax.com/en/astra/docs/loading-and-unloading-data-with-datastax-bulk-loader.html)


**📋 On this page**
- [A - Overview](#a---overview)
- [B - Prerequisites](#b---prerequisites)
- [C - Installation](#c---installation)
- [D - Usage Examples](#d---usage-examples)

## A - Overview

### 📘 What is DSBulk?

*DataStax Bulk Loader* or *DSBulk* is an efficient, flexible, easy-to-use command line utility that excels at loading, unloading, and counting data stored in Cassandra-compatible storage engines, such as OSS Apache Cassandra®, DataStax Astra DB and DataStax Enterprise (DSE).

DSBulk is commonly used to:

- **Load** data from JSON or CSV files to the database;
- **Unload** data stored in the database to JSON or CSV files;
- **Count** the number of rows in a given table.

```bash
# Load data
dsbulk load <options>

# Unload data
dsbulk unload <options>

# Count rows
dsbulk count <options>
```

Currently, CSV and JSON formats are supported for both loading and unloading data.

For more information about the DSBulk capabilities, please see the [reference documentation for DSBulk](https://docs.datastax.com/en/dsbulk/doc/).

### 📘  DSBulk and Astra DB

DataStax Bulk Loader or DSBulk can be used to load data into and unload data from your DataStax Astra DB database efficiently and reliably.

For more information about the DSBulk usage with Astra DB, please see the [reference documentation for DSBulk and Astra DB](https://docs.datastax.com/en/astra/docs/loading-and-unloading-data-with-datastax-bulk-loader.html).

## B - Prerequisites

- [Create an Astra Account](http://astra.datastax.com/)
- [Create an Astra Database](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-AstraDB-Instance)
- [Create an Astra Token](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token)
- [Download a Secure Connect Bundle](https://github.com/datastaxdevs/awesome-astra/wiki/Download-the-secure-connect-bundle)


## C - Installation

### ✅ Step 1: Download DSBulk

Get the latest distribution of DSBulk by going to [https://downloads.datastax.com/#bulk-loader](https://downloads.datastax.com/#bulk-loader).

Alternatively, use the `curl` tool to download a specific version of DSBulk:

```bash
curl -OL https://downloads.datastax.com/dsbulk/dsbulk-1.8.0.tar.gz
```

In this tutorial, we use Datastax Bulk Loader version `1.8.0`.

### ✅ Step 2: Unpack the distribution

Extract the archive:

```bash
tar -xvzf dsbulk-1.8.0.tar.gz
```

Find `dsbulk` inside the `bin` directory:

```bash
cd dsbulk-1.8.0/bin
./dsbulk help
```

## D - Usage Examples

Note that using DSBulk with Astra DB requires specifying your own [client id and client secret](https://github.com/datastaxdevs/awesome-astra/wiki/Create-an-Astra-Token), as well as your database [secure connect bundle](https://github.com/datastaxdevs/awesome-astra/wiki/Download-the-secure-connect-bundle). The client id, client secret, and secure connect bundle used in the examples below are no longer valid.

### ✅ Loading data into Astra DB from a CSV file

Example `dsbulk load` command:

```bash
./dsbulk load \
    -url /tmp/input.csv \
    -header true \
    -k my_keyspace \
    -t my_table \
    -u BBygiXTpFXPLeOAdQwRLBZBB \
    -p xUr4qUCjsdexniP5.0PE,e09FeZ6W1,6-OuhXTwYeUcImKvBok_P3Kh8qS1djJlRE6t_tcgneMIKhgznI7Mf6iKEGq6gZOv+MPKURA7c30Ws4atjbCwdx+WcgduZ-o43 \
    -b /tmp/secure-connect-my-database.zip

# where
# -url ........ CSV file
# -header ..... file header presence
# -k .......... keyspace name
# -t .......... table name
# -u .......... client id
# -p .......... client secret
# -b .......... secure connect bundle
```

Example table schema:

```sql
CREATE TABLE my_keyspace.my_table (
    id UUID,
    name TEXT,
    PRIMARY KEY(id)
);
```

Example CSV file with a header:

```csv
id,name
d270543c-62f5-4108-9548-5bbc50cd94fe,Alice
74871405-e108-4bf7-b4bf-2c3477ef7d6d,Bob
```

Example output:

```txt
total | failed | rows/s | p50ms | p99ms | p999ms | batches
    2 |      0 |      8 | 77.59 | 84.93 |  84.93 |    1.00
Operation LOAD_20220319-044851-396835 completed successfully in less than one second.
Last processed positions can be found in positions.txt
```

### ✅ Counting the number of rows in an Astra DB table

Example `dsbulk count` command:

```bash
./dsbulk count \
      -k my_keyspace \
      -t my_table \
      -u BBygiXTpFXPLeOAdQwRLBZBB \
      -p xUr4qUCjsdexniP5.0PE,e09FeZ6W1,6-OuhXTwYeUcImKvBok_P3Kh8qS1djJlRE6t_tcgneMIKhgznI7Mf6iKEGq6gZOv+MPKURA7c30Ws4atjbCwdx+WcgduZ-o43 \
      -b /tmp/secure-connect-my-database.zip 

# where
# -k .......... keyspace name
# -t .......... table name
# -u .......... client id
# -p .......... client secret
# -b .......... secure connect bundle
```

Example output for the table with 2 rows:

```txt
total | failed | rows/s | p50ms | p99ms | p999ms
    2 |      0 |      2 | 66.13 | 73.92 |  73.92
Operation COUNT_20220319-041624-950820 completed successfully in less than one second.
2
```

### ✅ Unloading data from Astra DB into a CSV file

Example `dsbulk unload` command:

```bash
./dsbulk unload \
    -k my_keyspace \
    -t my_table \
    -u BBygiXTpFXPLeOAdQwRLBZBB \
    -p xUr4qUCjsdexniP5.0PE,e09FeZ6W1,6-OuhXTwYeUcImKvBok_P3Kh8qS1djJlRE6t_tcgneMIKhgznI7Mf6iKEGq6gZOv+MPKURA7c30Ws4atjbCwdx+WcgduZ-o43 \
    -b /tmp/secure-connect-my-database.zip \
    > /tmp/output.csv

# where
# -k .......... keyspace name
# -t .......... table name
# -u .......... client id
# -p .......... client secret
# -b .......... secure connect bundle
```

Example output for the table with 2 rows:

```txt
total | failed | rows/s | p50ms | p99ms | p999ms
    2 |      0 |      2 | 71.37 | 83.89 |  83.89
Operation UNLOAD_20220319-181929-004308 completed successfully in less than one second.
```

For more examples, see 
> [Reference documentation for DSBulk](https://docs.datastax.com/en/dsbulk/doc/)

> [Reference documentation for DSBulk with Astra DB](https://docs.datastax.com/en/astra/docs/loading-and-unloading-data-with-datastax-bulk-loader.html)