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
