#A scalable on-line movie recommender

For recommendation part, we use the MovieLens dataset to build a movie recommender using collaborative filtering with Spark's Alternating Least Squares implementation. First we get and parse movies and ratings data into Spark RDDs. Then we build and use the recommender and persist it for later use in our on-line recommender system.

For front-end part,


For meta-data creation,

## architecture
diagram:


E-R diagram

## data
Recommendation dataset: MovieLens 20M dataSet

Permalink:http://grouplens.org/datasets/movielens/

meta-data: 



## cloud technologies
back-end: EC2, SNS, EMR, Apache Spark, S3, flask, ElasticSearch
front-end: