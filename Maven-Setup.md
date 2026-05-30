### 1. add the library to your project

Mayi is published on https://repo.tehbrian.dev.

Replace `[latest version]` with the [library's latest release](https://github.com/TehBrian/Mayi/tags).

```xml
<repository>
  <id>tehbrian</id>
  <url>https://repo.tehbrian.dev/releases/</url>
</repository>

<dependency>
  <groupId>dev.tehbrian</groupId>
  <artifactId>mayi-paper</artifactId>
  <version>[latest version]</version>
</dependency>
```

### 2. shade and relocate the dependency

Replace `[your plugin package]` with your plugin's package.

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-shade-plugin</artifactId>
      <version>3.2.4</version>
      <configuration>
        <dependencyReducedPomLocation>${project.build.directory}/dependency-reduced-pom.xml
        </dependencyReducedPomLocation>
        <relocations>
          <relocation>
            <pattern>dev.tehbrian.mayi</pattern>
            <shadedPattern>[your plugin package].libs.mayi</shadedPattern>
          </relocation>
        </relocations>
      </configuration>
      <executions>
        <execution>
          <phase>package</phase>
          <goals>
            <goal>shade</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```