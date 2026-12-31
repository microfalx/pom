# Parent POM

This project provides a parent POM with all required plugins configured to provide support to build any Java project,
regardless of its complexity.

## Java Libraries

Libraries only need to inherit from this POM. Sources and JavaDoc are attached by the `dist` profile. The following
plugins are managed (version and defaults) and can be used on demand:

* `japicmp-maven-plugin` - reports API changes against the last released version: `mvn package japicmp:cmp`
* `build-helper-maven-plugin` - additional source directories, artifacts, etc

## Spring Boot

Declare the plugin, in the application module or in the parent of a multi-module project:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
```

The executable JAR and `build-info.properties` are only created for modules which enable them:

```xml
<properties>
    <skip.spring.boot>false</skip.spring.boot>
</properties>
```

| Property              | Default  | Description                                         |
|-----------------------|----------|-----------------------------------------------------|
| `skip.spring.boot`    | `true`   | Skips the creation of the executable JAR            |
| `spring.boot.version` | `3.5.16` | The version of the Spring Boot plugin               |
| `spring.app.profiles` |          | The Spring profiles activated by `spring-boot:run`  |
