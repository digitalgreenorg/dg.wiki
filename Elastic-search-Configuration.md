**Install JDK**

`sudo apt-get install openjdk-6-jdk`

`export JAVA_HOME=/usr/lib/jvm/java-6-amd64`

`export PATH=$PATH :/usr/lib/jvm/java-6-amd64/bin`


**Install Elastic Search**

`wget http://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.20.2.zip`

`sudo unzip elasticsearch-0.20.2 -d /usr/local/elasticsearch`

`rm elasticsearch-0.20.2.zip`


**Add EC2 cloud plugin for elastic**

`cd /usr/local/elasticsearch/elasticsearch-0.20.2/`

`sudo bin/plugin -install elasticsearch/elasticsearch-cloud-aws/1.4.0`

**Start elastic in the background**

Elastic files are present in /usr/local/elasticsearch: `sudo bin/elasticsearch`