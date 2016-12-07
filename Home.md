Welcome to the Movie-Scene-Recommend wiki!
vim ~/.aws/credentials


```java
 aws ec2 run-instances --profile movie --image-id ami-b73b63a0 --count 1 --instance-type t2.micro --key-name mickaws --security-group-ids sg-6c286611
```

```java
aws ec2 create-key-pair --profile movie --region us-east-1 --key-name mickaws --query 'KeyMaterial' --output text > movieaws.pem
chmod 400 movieaws.pem 
```

```
aws ec2 describe-instances --filters "Name=instance-id,Values=i-05d7ce4f44a2999d9" --profile movie
```