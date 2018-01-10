1 install oracle jdk8
* wget  --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie;" 
http://download.oracle.com/otn-pub/java/jdk/8u152-b16/aa0333dd3019491ca4f6ddbe78cdb6d0/jdk-8u152-linux-i586.tar.gz?AuthParam=1514169785_538b7f7d3eac1c4ec581a2ad266dde03
* cp -r xxx /usr/local/java or tar -zxvf jdk-7u60-linux-x64.gz -C /usr/lib/jvm

* vim ~/.bashrc
* export JAVA_HOME=/usr/local/jdk　　　　----这里按照自己的路径更改添加
* export JRE_HOME=${JAVA_HOME}/jre
* export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
* export PATH=${JAVA_HOME}/bin:$PATH
* source ~/.bashrc
* java -version

2 install mysql5.7
https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04

* wget http://dev.mysql.com/get/mysql-apt-config_0.6.0-1_all.deb
* sudo dpkg -i mysql-apt-config_0.6.0-1_all.deb
* apt-get update
* apt-get install mysql-server
3 create database
CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
CREATE USER 'blaimar'@'%' IDENTIFIED BY 'blaimar123'
GRANT ALL PRIVILEGES ON blaimar.* TO 'blaimar'@'%'
4 apt-get install maven
apt-get install git
5 mysql workbench connect to aliyun server
 adding KexAlgorithms on sshd_config and restart ssh service.
KexAlgorithms curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1

Regualr deploy
git fetch --all  
git reset --hard origin/master 
git pull

. ./setantenv.sh
ant init -Denv=dev
ant codegen(ant databasegen---this would destory the database)
mvn clean package -Pdev
. ./server.sh start or . ./server.sh debug


