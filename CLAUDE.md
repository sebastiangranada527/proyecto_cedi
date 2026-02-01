# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Big Data processing infrastructure project (proyecto_cedi) that implements a complete data pipeline using Docker containers. The system processes historical order data (historicos_pedidos.csv) from a distribution center (CEDI) through an orchestrated suite of Big Data tools.

### Architecture

The system consists of five containerized services orchestrated via Docker Compose:

1. **HDFS Cluster** (Hadoop Distributed File System)
   - `namenode` (port 9870 web UI, 9000 HDFS access) - manages file system metadata
   - `datanode` - stores actual data blocks
   - Configured with replication factor of 1 (see hadoop_conf/hdfs-site.xml)

2. **Spark Cluster** (distributed data processing)
   - `spark-master` (port 8080 web UI, 7077 cluster communication)
   - `spark-worker` - executes Spark jobs
   - Version 3.1.2 with Hadoop 3.2 support

3. **Apache NiFi** (port 8081) - data ingestion and flow management
   - Mounts `./nifi_datos` to `/opt/nifi/data_datos` for accessing source data
   - Mounts `./hadoop_conf` to `/opt/nifi/hadoop_conf` for HDFS client configuration

4. **Jupyter with PySpark** (port 8888, Spark UI on 4040)
   - Interactive analysis and development environment
   - PySpark pre-configured for Spark cluster access
   - Notebooks stored in `./notebooks` mounted to `/home/jovyan/work`

All services communicate via the `bigdata-network` bridge network.

## Commands

### Starting and Stopping Services

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs for a specific service
docker-compose logs -f [namenode|datanode|spark-master|spark-worker|nifi|jupyter-spark]

# Restart a specific service
docker-compose restart [service-name]

# Check service status
docker-compose ps
```

### Accessing Services

- **HDFS NameNode UI**: http://localhost:9870
- **Spark Master UI**: http://localhost:8080
- **NiFi UI**: http://localhost:8081
- **Jupyter Notebook**: http://localhost:8888 (check logs for token: `docker-compose logs jupyter-spark`)
- **Spark Job UI** (when running from Jupyter): http://localhost:4040

### Working with HDFS

```bash
# Enter namenode container
docker exec -it namenode bash

# Inside namenode container - common HDFS commands:
hdfs dfs -ls /                          # List root directory
hdfs dfs -mkdir -p /data/input          # Create directory
hdfs dfs -put /path/to/file /data/      # Upload file
hdfs dfs -get /data/file /local/path    # Download file
hdfs dfs -cat /data/file                # View file contents
hdfs dfs -rm -r /data/dir               # Remove directory
```

### Working with Spark

```bash
# Enter spark-master container
docker exec -it spark-master bash

# Submit a Spark job
spark-submit --master spark://spark-master:7077 /path/to/script.py

# From Jupyter notebooks, connect to Spark cluster:
# SparkSession.builder.master("spark://spark-master:7077").getOrCreate()
```

## Data Structure

### Source Data: historicos_pedidos.csv

Located in `nifi_datos/historicos_pedidos.csv` (17MB). Contains historical order data with columns:
- MES DESPACHO, #DESPACHO - Dispatch date and ID
- FAMILIA, COD FAMILIA - Product family classification
- CODIGO PRODUCTO, PRODUCTO - Product code and description
- COD SEDE, SEDE #, DIRECCION RECEPTOR, CIUDAD RECEPTOR - Customer location info
- CANTIDAD SOLICITADA, CANTIDAD DESPACHADA, SOLICITADO VS DESPACHADO - Order quantities
- COSTO UNITARIO, COSTO TOTAL - Cost information
- Centro Costo, CLIENTE #, CATEGORIA - Cost center and customer data

Product categories include: EPP (Personal Protection Equipment), BOLSAS (Bags), IMPLEMENTOS (Tools), QUIMICOS (Chemicals).

## Configuration Files

### Hadoop Configuration (hadoop_conf/)

- **core-site.xml**: Defines HDFS default filesystem as `hdfs://namenode:9000`
- **hdfs-site.xml**: Sets replication factor to 1 (single-node setup)

These configs are mounted into the NiFi container for HDFS integration.

## Development Workflow

1. **Data Ingestion**: Design NiFi flows to read from `nifi_datos/` and write to HDFS
2. **Processing**: Use Spark (via PySpark in Jupyter) to process data from HDFS
3. **Analysis**: Develop analyses in Jupyter notebooks, stored in `notebooks/`
4. **Cluster Access**: All services resolve each other by container name (namenode, spark-master, etc.)

When writing PySpark code, use `hdfs://namenode:9000` as the HDFS base path and `spark://spark-master:7077` as the Spark master URL.
