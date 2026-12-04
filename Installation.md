# Requirements

| japkit | JDK to run the compiler | Your project's target (`release`) |
|--------|-------------------------|-----------------------------------|
| 3.x    | 21 or newer             | any supported by your JDK, e.g. 17 or 21 |
| 2.0    | 17 or newer             | 17 or newer |

japkit runs inside the Java compiler, so japkit 3.x needs a JDK 21+ for the build. The generated code and your project can still target an older Java release.

# Apache Maven

If you are using Maven your pom.xml should look like this:

```xml
	<properties>
		<japkit.version>3.0</japkit.version>
		<m2e.apt.activation>jdt_apt</m2e.apt.activation>
	</properties>
	...
	<dependencies>
		<!-- provides annotations like @Trigger, @Class, @Field -->
		<dependency>
			<groupId>com.github.japkit</groupId>
			<artifactId>japkit-annotations</artifactId>
			<version>${japkit.version}</version>
		</dependency>
	</dependencies>
	...
	<build>
		<plugins>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.16.0</version>
				<configuration>
					<release>21</release> <!-- or an older release, e.g. 17 -->
					<annotationProcessorPaths>
						<path>
							<groupId>com.github.japkit</groupId>
							<artifactId>japkit-all-nogroovy</artifactId>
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
Replace `my.trigger.annotations.package` with the name of the package where you define your trigger annotations.

Which artifact to put on the annotation processor path:
* `japkit-all-nogroovy` – the annotation processor with Java EL (Jakarta EL). Sufficient in most cases.
* `japkit-all` – additionally supports Groovy expressions and templates (`lang = "GroovyScript"` etc.).
* `japkit-all-javael3` – deprecated alias of `japkit-all`, kept for compatibility.

Using `annotationProcessorPaths` is the most recent way to setup annotation processors in Maven (since version 3.5 of maven-compiler-plugin). It's advantage is the separation of the annotation processor dependencies from the other dependencies which helps to prevent collisions on classpath. But there are still some issues with that approach:
* Due to [MCOMPILER-272](https://issues.apache.org/jira/browse/MCOMPILER-272) you will run into issues when having multiple annotation processors with transitive dependencies.
* The `tycho-jdt-compiler` does also not support `annotationProcessorPaths` yet. See [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=486136).

If any of this is a concern to you, a workaround is to add `japkit-all-*` as a project dependency with `<optional>true</optional>` in your pom.xml instead of using `annotationProcessorPaths`. If you have multiple annotation processors, do not mix both approaches.

# Eclipse
You need an Eclipse version that supports Java 21 (for japkit 3.x). Make sure you have the latest version of the [m2e-apt](https://marketplace.eclipse.org/content/m2e-apt) plugin installed, which picks up and applies the annotation processor settings from pom.xml automatically. 

If you use (an older version of) Spring Tool Suite or Spring IDE please make sure to deactivate the following options:

![STS](https://raw.githubusercontent.com/wiki/japkit/japkit/spring-tool-suite.png)

Those options are similar to what m2e-apt does but they only work if Spring Boot's configuration metadata processor is on classpath. In any other case they will **disable** annotation processing for your project.
