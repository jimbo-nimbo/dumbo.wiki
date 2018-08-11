## Day one
I thought it's a good idea to write down the problems I encountered, so that I would have a better understanding of what happened today, and also give you guys a little insight of how to use Spark.

The first thing to keep in mind, is that you should use the latest version of spark, and also spark java client. I was using an old java client, so they weren't compatible, and it took me hours to find out what the problem was.

I can run the word count example in local mode. But I can't run it when setting the master to be the Spark master I create on my VM (client mode). But the interesting part is when using `spark-submit`, the program will run at its best!
The problem has something to do with serializing lambdas, so if I change the lambdas to Java 7 functions, I'm expecting it to be ok (I have **not** tested it yet, and probably won't).

The next thing I'm trying to find out is the difference between
```
SparkSession spark = SparkSession
                .builder()
                .appName("JavaWordCount")
                .master("spark://192.168.122.118:7077")
                .getOrCreate();
```
and
```
SparkConf conf = new SparkConf().setMaster("spark://192.168.122.118:7077").setAppName("WorkCountAppCom");
JavaSparkContext sc = new JavaSparkContext(conf);
```

Also, I haven't tested what will happen if I don't specify the master.

So,
1. I should try to fix serialization,
2. I should understand the difference between SparkSession and SparkContext,
3. Test what will happen if I don't specify the master.

## Day two
If you have any problems, be sure to check this website first: [Common Spark Troubleshooting](https://www.datastax.com/dev/blog/common-spark-troubleshooting)

### The serializing problem
Lambdas would be serialized and sent to the workers to get their job done. In the worker, the serialized lambda should get deserialized, but how? When running the program in the driver and not using `spark-sumbit`, the workers don't know the class with that they could deserialze the sent lambdas.
We won't encounter this problem when using `spark-sumbit`, because in this way, the jar file will get distributed across workers.
The solution is setting the config to distribute jar files:
```
conf.setJars(new String[]{"/path/to/jar/with/your/class.jar"});
```
Note: It is strongly not recommended to use this approach for running spark programs. The best practice is to use `spark-submit` in the first place.

### Not specifying the master in code
When using `spark-submit` you should explicitly tell the command to use the master you already deployed. The default value is local.
If you run the program using the IDE (with no use of `spark-submit`, you will get an error telling you that the master should be specified!

### Running on mac
The worker was on ubuntu, so there were some problems using Spark on mac. For example, I couldn't get the result (files) from ubuntu workers on my mac, because file transfer between the VM and host was impossible (or at least not known to spark driver). Another example is that every worker should have access to every file. So if the file is in MacOS, workers will not have them and you will encounter an error.

### Difference between `SparkSession` and `SparkContext`
**SparkContext:**
Prior to Spark 2.0.0 `SparkContext` was used as a channel to access all spark functionality.
The spark driver program uses spark context to connect to the cluster through a resource manager (YARN or Mesos, etc).
`SparkConf` is required to create the spark context object, which stores configuration parameter like `appName` (to identify your spark driver), application, number of core and memory size of executor running on worker node.

In order to use APIs of SQL, HIVE, and Streaming, separate contexts need to be created.

Example:
```
val conf = new SparkConf().setAppName(“RetailDataAnalysis”).setMaster(“spark://master:7077”).set(“spark.executor.memory”, “2g”)
val sc = new SparkContext(conf)
```

**Spark Session:**
Spark 2.0.0 onwards, `SparkSession` provides a single point of entry to interact with underlying Spark functionality and allows programming Spark with DataFrame and Dataset APIs. All the functionality available with sparkContext are also available in sparkSession.

In order to use APIs of SQL, HIVE, and Streaming, no need to create separate contexts as sparkSession includes all the APIs.

Once the SparkSession is instantiated, we can configure Spark’s run-time config properties.

Example:
```
val spark = SparkSession
                .builder()
                .appName("WorldBankIndex")
                .getOrCreate()

spark.conf.set("spark.sql.shuffle.partitions", 6)
spark.conf.set("spark.executor.memory", "2g")
```

Spark 2.0.0 onwards, it is *better* to use `SparkSession` as it provides access to all the spark Functionalities that sparkContext does. Also, it provides APIs to work on DataFrames and Datasets.