1 set env . ./setantenv.sh
2 configure tomcat contextpath 
ant configureserver
3 init environment
ant init -Denv=local for local
ant init -Denv=dev for dev
4 ant databasegen->generate database
ant codegen ->generate model
5 mvn clean package ->deploy war
6 . ./server.sh debug or mvn jetty:run or mvnDebug jetty:run-> start tomcat server
for background start ,please got tomcat bin path run

access url thrid-web/data to init the data