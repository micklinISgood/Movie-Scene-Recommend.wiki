#A scalable on-line movie recommender

Clickable website link:

## Abstract
For recommendation part, we use the MovieLens dataset to build a movie recommender using collaborative filtering with Spark's Alternating Least Squares implementation. First we get and parse movies and ratings data into Spark RDDs. Then we build and use the recommender and persist it for later use in our on-line recommender system.



## architecture


## data
Recommendation dataset: MovieLens 20M dataSet
The dataset describes 5-star rating and free-text tagging activity from MovieLens, a movie recommendation service. It contains 100004 ratings and 1296 tag applications across 9125 movies. These data were created by 671 users between January 09, 1995 and October 16, 2016. This dataset was generated on October 17, 2016. Users were selected at random for inclusion. 

All selected users had rated at least 20 movies. 
Movie information is contained in the file movies.csv. Each line of this file after the header row represents one movie, and has the following format:movieId,title,genres

All ratings are contained in the file ratings.csv. Each line of this file after the header row represents one rating of one movie by one user, and has the following format:userId,movieId,rating,timestamp

Permalink:http://grouplens.org/datasets/movielens/

## collaborative filtering


##


## cloud technologies
back-end: EC2, SNS, EMR, Apache Spark, S3, flask, ElasticSearch
front-end: