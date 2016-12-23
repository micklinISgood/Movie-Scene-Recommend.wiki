Welcome to the Movie-Scene-Recommend wiki!

##[Host](http://54.221.40.5:8111/)
##[Responsive Host](http://54.221.40.5:3000/)

##[Report] (https://docs.google.com/document/d/1cLaVZ1n4cIBSa9DWjnCRk1Gv9aPh-DwvLVotcETfWhg/edit?ts=5856f6d9)
vim ~/.aws/credentials


```java
 aws ec2 run-instances --profile movie --image-id ami-b73b63a0 --count 1 --instance-type t2.micro --key-name mickaws --security-group-ids sg-6c286611
```
```java
ssh -i movieaws.pem ec2-user@ec2-54-221-40-5.compute-1.amazonaws.com
```


```java
aws ec2 create-key-pair --profile movie --region us-east-1 --key-name mickaws --query 'KeyMaterial' --output text > movieaws.pem
chmod 400 movieaws.pem 
```

```
aws ec2 describe-instances --filters "Name=instance-id,Values=i-05d7ce4f44a2999d9" --profile movie
```


```java
sudo yum install git
sudo easy_install pip
sudo ln -s /usr/local/bin/pip /usr/bin/pip
sudo pip install sqlalchemy,flask,flask_socketio,eventlet
```