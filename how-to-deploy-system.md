*  set env . ./setantenv.sh
   configure tomcat contextpath 
* ant configureserver
  init environment
* ant init -Denv=local for local
  ant init -Denv=dev for dev(this step is to inital the configure file of ant databasegen)
*  ant databasegen->generate database
  ant codegen ->generate model
*  mvn clean package ->deploy war
* . ./server.sh debug or mvn jetty:run or mvnDebug jetty:run-> start tomcat server
  for background start ,please got tomcat bin path run

* access url thrid-web/data to init the data