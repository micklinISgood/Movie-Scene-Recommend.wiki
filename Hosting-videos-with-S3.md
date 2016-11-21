### Upload Videos to S3 and Enable hosting static website
![img](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/front_end/host%20publicly.png)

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
![img](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/front_end/set%20bucket%20privacy.png)

[modify src for each video](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/front_end/test.html#L9) 
