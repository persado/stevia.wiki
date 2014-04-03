In this 10-minute guide we will display the setup of a Stevia project, from zero to a complete test execution with a test report. We have tried to make everything as clear-cut as possible, but feel free to contact us if something is not as obvious to you.

## Prerequisites
1. Basic knowledge of Maven ([[http://maven.apache.org]])
2. Familiarity with Java and Spring Framework ([[http://spring.io]])
3. Familiarity with an IDE (we will use Eclipse Kepler J2EE as an example)

## Project basics - create a new project
In Eclipse, go to the empty area on the left and right-click, select a new Java Project.

<p align="center"><img alt="Create a java project" src="https://raw.githubusercontent.com/persado/stevia/master/doc/wiki/image001.png"/></p>

In the new project created, you should enable the Maven plugin, this is easily done via the right-click context menu, select "Configure -> Convert to Maven project"

<p align="center"><img alt="Configure as maven project" src="https://raw.githubusercontent.com/persado/stevia/master/doc/wiki/image002.png"/></p>

In the dialog that will be presented, add the Group Id, Artifact Id, version in order to create the pom xml of your maven project:

<p align="center"><img alt="maven details" src="https://raw.githubusercontent.com/persado/stevia/master/doc/wiki/image003.png"/></p>

Now, on the pom.xml you must provide as dependency the Stevia project info and the sonatype repository in order to be resolved via maven and downloaded. Also, include the surefire plugin in order for the tests to be included on maven execution cycle. See below the three extracts: `dependencies`, `repositories` and within the `build` tag, `plugin` for the surefire plugin:

	<dependencies>
		<dependency>
			<groupId>com.persado.oss.quality.stevia</groupId>
			<artifactId>stevia-core</artifactId>
			<version>0.8.7-SNAPSHOT</version>
		</dependency>
	</dependencies>
	
	<repositories>
		<repository>
			<id>sonatype-snapshots</id>
			<name>OSS Sonatype Snapshot Repository</name>
			<url>https://oss.sonatype.org/content/repositories/snapshots</url>
		</repository>
	</repositories>
	
	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-surefire-plugin</artifactId>
		<version>2.14</version>
			<configuration>
				<skipTests>false</skipTests>
			</configuration>
			<executions>
			  <execution>
				<id>default-test</id>
				<phase>test</phase>
				<configuration>
					<suiteXmlFiles>
				    		<suiteXmlFile>src/test/java/testng.xml</suiteXmlFile>
					</suiteXmlFiles>
				</configuration>
			</execution>
		</executions>
	</plugin>

The complete pom.xml (with your additions as above) should be looking like the one below:

<p align="center"><img alt="maven details" src="https://raw.githubusercontent.com/persado/stevia/master/doc/wiki/image004.png"/></p>

(We're half-way there. Time for a break; continue below with the interesting stuff... `code`.)


