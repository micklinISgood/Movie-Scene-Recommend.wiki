### parse watch interval to ratings

We initially assign 0 to each video for an user. There are 36 videos in our case. (not sure)

Given a video M1 length 2 mins, i.e. 120 seconds, we get a unit of 1/4 if the user X watched 30 seconds on this video, simply 30/120.

When an user watches the same video, we simply append the unit to the video. 
So, if the user X watch 120 seconds on the video this time, we will have (1+ 1/4), i.e. 1.25.

Finally, for each user, we pick up the max rating of all his/her units and normalize the max to 5. For example, we got a distribution as following.

user | movie | rating
---|---|---
X | M1 | 8
X | M2 | 4

Normalize 8 to 5. And other values multiply the ratio, 5/8 in this case. Then, the result is:

user | movie | rating
---|---|---
X | M1 | 5
X | M2 | 2.5



then feed the ratings to movie recommendation pyspark

https://github.com/databricks/spark-training/blob/master/machine-learning/python/solution/MovieLensALS.py#L14


###Whole code

http://stackoverflow.com/questions/28782940/load-csv-file-with-spark

https://github.com/databricks/spark-training/blob/master/machine-learning/python/solution/MovieLensALS.py


Connect pyspark ,elastic search


https://qbox.io/blog/elasticsearch-in-apache-spark-python


```java
s3://aws-logs-612129620405-us-east-1/ml-20/movies.csv
s3://aws-logs-612129620405-us-east-1/ml-20/ratings.csv
```



[input to model](https://github.com/jadianes/spark-movie-lens/blob/master/app.py#L26-L36)

```
http://35.166.137.8:5432/1/ratings/120
[["Race the Sun (1996)", 3.11048482742373, 147]]
http://35.166.137.8:5432/1/ratings/12
[["Dracula: Dead and Loving It (1995)", 2.898861077397057, 3845]]
Returns: an RDD with format (movieTitle, movieRating, numRatings)
```

join title
```
https://github.com/jadianes/spark-movie-lens/blob/master/engine.py#L47
```

```java
export SPARK_HOME=/usr/lib/spark
export PYTHONPATH=$SPARK_HOME/python/lib/py4j-0.9-src.zip:$PYTHONPATH
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/build:$PYTHONPATH
```

```java
09:48 still for all movie
```
