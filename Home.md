# Deployment notes

* jdk8 installed (run java -version)
* maven 3.x installed (run mvn -version)
* goto project home - cd parsed-text-reviewer/
* verify configs at /parsed-text-reviewer/src/main/resources/application.properties:
  * server.port=80
  * server.contextPath=/c4curator
* /parsed-text-reviewer/mvn clean package
* /parsed-text-reviewer/java -jar target/c4-curator-0.1.0.jar
* app should be available at http://localhost/c4curator/
