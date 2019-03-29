## Iceberg Read: ClassNotFound Error
> Exception in thread "main" java.lang.NoClassDefFoundError: com/google/common/collect/FluentIterable

Updated Dependency on the following (default was 11.0.2) -
    <!-- https://mvnrepository.com/artifact/com.google.guava/guava -->
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>27.1-jre</version>
    </dependency>

***

## Spark SQL error on Iceberg read
> Caused by: org.apache.spark.sql.AnalysisException: Unsupported data source type for direct query on files: iceberg;

>	at 
> org.apache.spark.sql.execution.datasources.ResolveSQLOnFile$$anonfun$apply$4.applyOrElse(rules.scala:56)
>	... 51 more

Offending code line was

`Dataset<Row> updated= spark.sql("SELECT * FROM iceberg.company where date_updated != 0");`

**Solution**




