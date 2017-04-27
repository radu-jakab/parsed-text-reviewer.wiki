# Deployment notes

* jdk8 installed
* maven 3.x installed
* goto project home - cd parsed-text-reviewer/
* make sure port is set to 80 - /parsed-text-reviewer/src/main/resources/application.properties config server.port=80
* notice webapp url config server.contextPath=/c4curator
* mvn clean package
* java -jar target/c4-curator-0.1.0.jar
* app should be available at http://localhost/c4curator/
