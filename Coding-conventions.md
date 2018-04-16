# Formatting
The coding conventions defined in soot_checkstyle_checks.xml are automatically checked with [Maven Checkstyle plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/) and the build fails if the conventions are not followed.

```
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-checkstyle-plugin</artifactId>
	<version>${maven-checkstyle-plugin.version}</version>
	<dependencies>
		<dependency>
			<groupId>com.puppycrawl.tools</groupId>
			<artifactId>checkstyle</artifactId>
			<version>${checkstyle.version}</version>
		</dependency>
	</dependencies>
	<executions>
		<execution>
			<id>validate</id>
			<phase>validate</phase>
			<configuration>
				<propertyExpansion>config_loc=${checkstyle.dir.path}</propertyExpansion>
				<configLocation>${checkstyle.file.path}</configLocation>
				<encoding>UTF-8</encoding>
				<consoleOutput>true</consoleOutput>
				<failsOnError>true</failsOnError>
				<violationSeverity>warning</violationSeverity>
			</configuration>
			<goals>
				<goal>check</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```
