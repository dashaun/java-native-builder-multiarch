# Multi-Architecture Cloud Native Buildpack for GraalVM Native Images

Proof of concept demonstrating a single Cloud Native Buildpack (`dashaun/java-native-builder-multiarch`) capable of building Spring Boot GraalVM native images for both AMD64 and ARM64 from one builder reference.

> [!NOTE]
> This repository preserves the original Spring Boot 3.0 proof of concept. For the full walkthrough, read the [Java Native Builder Multiarch series on dashaun.com](https://dashaun.com/series/java-native-builder-multiarch/) and see the follow-up builder in [`paketo-arm64`](https://github.com/dashaun/paketo-arm64).

## Quick Start

```bash
# Make a new directory and switch to it
mkdir java-native-builder-multiarch-test
cd java-native-builder-multiarch-test

# Create a Spring Boot 3 application
curl https://start.spring.io/starter.tgz -d dependencies=web,actuator -d javaVersion=17 -d bootVersion=3.0.0-SNAPSHOT -d type=maven-project | tar -xzf -

# Remove the last line of the pom.xml file (on macOS)
sed -i '' -e '$ d' pom.xml
# Add the new profile to the end of the pom.xml, replacing the line we just deleted
echo "
  <profiles>
    <profile>
      <id>dashaun</id>
      <build>
        <plugins>
          <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
              <image>
                <builder>dashaun/java-native-builder-multiarch:7.37.0</builder>
              </image>
            </configuration>
          </plugin>
        </plugins>
      </build>
    </profile>
  </profiles>
</project>" >> pom.xml

# Build the application using the multiarch builder on AMD64 or ARM64
./mvnw -Pnative,dashaun spring-boot:build-image

# Run the image
docker run -p 8080:8080 demo:0.0.1-SNAPSHOT &

# Test with HTTPie
http :8080/actuator/health

# Test with curl
curl http://localhost:8080/actuator/health
```

## How the Multi-Architecture Manifest Is Built

```bash
docker manifest create dashaun/java-native-builder-multiarch:7.37.0 --amend dashaun/java-native-builder-arm64:7.37.0 --amend paketobuildpacks/builder:tiny
docker manifest push dashaun/java-native-builder-multiarch:7.37.0
docker manifest create dashaun/java-native-builder-multiarch:latest --amend dashaun/java-native-builder-arm64:7.37.0 --amend paketobuildpacks/builder:tiny
docker manifest push dashaun/java-native-builder-multiarch:latest
```

## Related Reading

- [Java Native Builder Multiarch series on dashaun.com](https://dashaun.com/series/java-native-builder-multiarch/)
- [Multi-Architecture Builder Proof of Concept blog post](https://dashaun.com/posts/multiarch-builder-poc/)
- [Paketo Buildpacks Multi-Architecture Builder (`paketo-arm64`)](https://github.com/dashaun/paketo-arm64)

---

By [DaShaun Carter](https://dashaun.com) · [More Cloud Native Buildpacks & Spring Boot demos](https://github.com/dashaun)
