### Upload Videos to S3 and Enable static website hosting

![img](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/S3_hosting/host%20publicly.png)

### Add access permission to your bucket in properties tab
#### Replace your bucket name "Resource": "arn:aws:s3:::<b>yourBucketName</b>/*"
```java
{
	"Version": "2008-10-17",
	"Statement": [
		{
			"Sid": "AddPerm",
			"Effect": "Allow",
			"Principal": {
				"AWS": "*"
			},
			"Action": "s3:GetObject",
			"Resource": "arn:aws:s3:::sadmovie/*"
		}
	]
}
``` 
![img](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/S3_hosting/edit_bucket_policy.png)
![img](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/S3_hosting/set%20bucket%20privacy.png)

### modify test.html locally and upload to your S3 to get a test url
```java
$ wget https://raw.githubusercontent.com/micklinISgood/Movie-Scene-Recommend/master/S3_hosting/test.html
```
[modify src for each video](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/front_end/test.html#L10) 

[reference](http://www.sysmoth.com/streaming-videos-through-amazon-s3-cloudfront-and-html5/)