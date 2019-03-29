## dataframe incompatible with Iceberg schema
Occurs in commit - [36147cb](https://github.com/masterchief2007/floeberg/commit/36147cb11b01ee7411a333687b2b2537851bbcc5)
### Problem Statement
> Exception in thread "main" java.lang.IllegalArgumentException: Cannot write incompatible dataframe to table with schema:

> table {
>   1: id: required string
>   2: company_type: optional string
>   3: name: optional string
>   4: website: optional string
>   5: date_created: optional long
>   6: date_updated: optional long
> }

Error Log says -
> Saving same Data in Iceberg ........

> Exception in thread "main" java.lang.IllegalArgumentException: Cannot write incompatible dataframe to table with schema:
>
> table {
>   1: id: required string
>   2: company_type: optional string
>   3: name: optional string
>   4: website: optional string
>   5: date_created: optional long
>   6: date_updated: optional long
> }
> 
> Problems:
> * id should be required, but is optional
> * company_type is out of order, before id
> * date_created is out of order, before website
> 	at org.apache.iceberg.spark.source.IcebergSource.createWriter(IcebergSource.java:83)
> 	at org.apache.spark.sql.DataFrameWriter.save(DataFrameWriter.scala:256)
> 	at org.apache.spark.sql.DataFrameWriter.save(DataFrameWriter.scala:228)
> 	at com.masterchief.App.saveInIceberg(App.java:82)
> 	at com.masterchief.App.main(App.java:54)

***
### Solution
???
Hmm... Looks like spark+parquet is created schema using catalyst in alphabetical order, throwing iceberg off.
Spark Javadoc states there is no guarantee of order.
Got around this by creating data in the form of Dataset<Row> and supplying a schema in StructType.


## ERROR during Iceberg write - java.lang.NoClassDefFoundError: 
Could not initialize class org.apache.iceberg.avro.TypeToSchema

checking logs shows -
> Caused by: java.lang.ClassNotFoundException: org.apache.avro.LogicalTypes
> 	at java.net.URLClassLoader.findClass(URLClassLoader.java:382)
> 	at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
> 	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:349)
> 	at java.lang.ClassLoader.loadClass(ClassLoader.java:357)

### Solution
Looks like it is resolved in 
https://issues.apache.org/jira/browse/SPARK-24771
So Avro can be upgraded to 1.8.2 , as avro 1.7.7 which was implicitly linked does not have this class.
Also see https://github.com/apache/incubator-hudi/issues/517

_Upgrading Avro to 1.8.2_ resolved the above classNotFound error.


