## 介绍 ##
Get Started:
https://docs.mongodb.org/getting-started/python/

Extend:
Mongodb千万级数据在python下的综合压力测试及应用探讨
http://cloud.51cto.com/art/201311/418290.htm

Books:
http://www.runoob.com/mongodb/mongodb-tutorial.html


### intall pymongo ###
> pip install pymongo

### download mongdb ###
URL:
https://www.mongodb.org/dr/fastdl.mongodb.org/win32/mongodb-win32-x86_64-3.0.7.zip/download

### set classpath ###
D:\tool\mongodb\mongodb-win32-x86_64-3.0.7\bin

### run mongdb ###
first should mkdir
> $ mkdir /data/db

> windows: d:/data/db

then run 
> $ ./mongod

### linux 下面 安装 ###
#### 创建一个文件 ####
create a /etc/yum.repos.d/mongodb-org-2.6.repo
#### 安装 ####
yum install -y mongodb-org

#### 排除自动升级 ####
/etc/yum.conf 

exclude=mongodb-org,mongodb-org-server,mongodb-org-shell,mongodb-org-mongos,mongodb-org-tools


## python 链接的例子 ##
https://github.com/mongolab/mongodb-driver-examples/blob/master/python/pymongo_simple_example.py