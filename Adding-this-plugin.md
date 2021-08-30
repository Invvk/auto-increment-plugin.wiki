To save you the headache, this plugin has been deployed in [maven central](https://search.maven.org/artifact/io.github.invvk/auto-increment-plugin/1.1.1/maven-plugin)<br>
 so no extra configuration needed! all you have to do is to add this plugin in `<build>`. <br>
and replace `VERSION` with the version that is appearing up in badge and remove the `v`.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.invvk/auto-increment-plugin.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22io.github.invvk%22%20AND%20a:%22auto-increment-plugin%22)

```xml
<plugin>
  <groupId>io.github.invvk</groupId>
  <artifactId>auto-increment-plugin</artifactId>
  <version>VERSION</version>
  <executions>
      <execution>
          <goals>
              <goal>modifyVersion</goal>
          </goals>
      </execution>
  </executions>
</plugin>
```