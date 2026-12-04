# Spark 4.1.4 + Delta Lake 4.4.1 + Avatica 1.29.0

## Runtime matrix

- Apache Spark / PySpark: 4.1.4
- Java: 21
- Scala binary version: 2.13
- Delta Lake: 4.4.1
- Avatica standalone JDBC client: 1.29.0
- Oracle JDBC: ojdbc8 23.2.0.0

Delta 4.4.1 publishes a Spark 4.1-specific Maven artifact:
`io.delta:delta-spark_4.1_2.13:4.4.1`.

This is why the Dockerfile downloads `delta-spark_4.1_2.13`, rather than the generic
`delta-spark_2.13` coordinate used by earlier Delta releases.

## Build

```bash
docker build -t bank-forecast-spark:4.1.4-delta4.4.1-avatica1.29.0 .
```

Use the same image for Spark driver and executor pods.

## Delta Spark session

For applications that use Delta tables, configure:

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("bank-balance-forecast")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
    .getOrCreate()
)
```

If the project uses only ordinary Parquet, Delta is optional. It is included here because
you explicitly requested Delta Lake 4.4.1.

## Druid Avatica

The Avatica standalone JAR is placed in `$SPARK_HOME/jars` for both driver and executors.

Typical driver class:
`org.apache.calcite.avatica.remote.Driver`

Typical Druid SQL Avatica URL:
`jdbc:avatica:remote:url=https://<druid-router>:<port>/druid/v2/sql/avatica/`

Confirm the exact endpoint, authentication mode, TLS and server-side Druid Avatica compatibility
with your Druid deployment. A newer client JAR does not by itself prove compatibility with
every server configuration; test a JDBC connection from a pod in the target namespace.

## Oracle JDBC

Driver class:
`oracle.jdbc.OracleDriver`

Example URL:
`jdbc:oracle:thin:@//<oracle-host>:<port>/<service-name>`

The Oracle JDBC JAR is available to Spark JVMs. `python-oracledb` is included for Python-side
utilities; Spark JDBC uses the JAR.

## Security

Do not bake passwords, wallets, keytabs, tokens or private certificates into the image.
Inject secrets at runtime through Kubernetes Secrets or your approved secret manager.
Mount enterprise CA certificates / truststores when required.

This is a Spark driver/executor image, not an Airflow scheduler image. Validate the installed
Apache Spark Kubernetes Operator version and Spark 4.1.4 support before deploying.
