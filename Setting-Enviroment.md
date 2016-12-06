```
git clone git@bitbucket.org:project/project.git -b develop_one --single-branch
```
```
conda install psycopg2
```
```
sudo easy_install pip
sudo pip install sqlalchemy
sudo yum install python27-psycopg2.x86_64 
```

Create credentials file

Create the file ~/.aws/credentials (Mac/Linux) or %USERPROFILE%\.aws\credentials (Windwos) as follows:
```python
[default]
aws_access_key_id = AxxxA
aws_secret_access_key = Zxxxr
region = eu-west-1

[jekyl]
aws_access_key_id = AxxxA
aws_secret_access_key = Zxxxr
region = eu-west-1

[hyde]
aws_access_key_id = AxxxZ
aws_secret_access_key = CxxxZ
region = eu-west-1
From now on, you may use a code like this:
```
Use default profile
```python
import boto
con = boto.connect_s3()
```
Use explicit profile set by AWS_PROFILE env. var

(this is my favourite option keeping profile name out of code and still giving the deployer of my application a chance to pick specific profile)
```python
$ export AWS_PROFILE=jekyl
```
and keep your code as simple as before:
```python
import boto
con = boto.connect_s3()
```
Specify explicit profile in your code
```python
import boto
con = boto.connect_s3(profile_name="jekyl")
```