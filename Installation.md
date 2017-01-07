# Apache Maven

If you are using Maven your pom.xml should look like this:

```xml
	<properties>
		<japkit.version>1.2.0</japkit.version>
		<m2e.apt.activation>jdt_apt</m2e.apt.activation>
	</properties>
	...
	<dependencies>
		<!-- provides annotations like @Trigger, @Class, @Field -->
		<dependency>
			<groupId>com.github.stefanocke.japkit</groupId>
			<artifactId>japkit-annotations</artifactId>
			<version>${japkit.version}</version>
		</dependency>
		<!-- optional. provides annotations to generate annotations-->
		<dependency>
			<groupId>com.github.stefanocke.japkit</groupId>
			<artifactId>japkit-annotationtemplates</artifactId>
			<version>${japkit.version}</version>
		</dependency>
	</dependencies>
	...
	<build>
		<plugins>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.5.1</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
					<annotationProcessorPaths>
						<path>
							<groupId>com.github.stefanocke.japkit</groupId>
							<artifactId>japkit-all</artifactId>
							<version>${japkit.version}</version>
						</path>
					</annotationProcessorPaths>
					<compilerArgs>
						<compilerArg>
							-Aannotations=my.trigger.annotations.package.*
						</compilerArg>
					</compilerArgs>
				</configuration>
			</plugin>
	
		</plugins>
	</build>
```
