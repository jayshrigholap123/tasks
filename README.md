sudo apt update
sudo apt install maven
mvn -version

mvn archetype:generate -DgroupId=com.example -DartifactId=MyApp -DinteractiveMode=false
cd DemoProject
Tree
Property file in pom.xml
<properties>
<maven.compiler.source>8</maven.compiler.source>
<maven.compiler.target>8</maven.compiler.target>
<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

mvn compile
Add goal file in pom
<build>
<plugins>
<plugin>
<groupId>org.codehaus.mojo</groupId>
<artifactId>exec-maven-plugin</artifactId>
<version>3.0.0</version>
<configuration>
<mainClass>com.example.App</mainClass>
</configuration>
</plugin>

</plugins>
</build>

Step 7
mvn exec:java
Step 8
mvn package
Step 9
java -jar target/DemoProject-1.0-SNAPSHOT.jar
mvn package
Step 9
java -jar target/DemoProject-1.0-SNAPSHOT.jar
