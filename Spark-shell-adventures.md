## Invoke spark-shell with Iceberg
1. Built the current release of Iceberg locally.
2. Use the runtime jar to access local Iceberg files.

**Example**

`$ spark-shell --jars ~/projects/incubator-iceberg/runtime/build/libs/iceberg-runtime-c209278.dirty.jar`

### Read some data
The hello world program has already written some data to the target/data folder of my project. I just want to look at the data written to disk using Iceberg.

`scala> val df= spark.read.format("iceberg").load("target/data");`

df: org.apache.spark.sql.DataFrame = [id: string, company_type: string ... 4 more fields]

....

....

### Run a Filter on the data
`scala> val updated = df.where("date_updated != 0");`

 updated: org.apache.spark.sql.Dataset[org.apache.spark.sql.Row] = [id: string, company_type: string ... 4 more fields]

......

......
