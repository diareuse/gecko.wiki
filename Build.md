You need JDK 11 to complete the build successfully.

> Newer versions of the JDK are untested and can produce unwanted results.

```bash
./gradlew assemble publishToMavenLocal
```

```groovy
repositories {
    mavenLocal()
}

dependencies {
    implementation "io.github.diareuse:gecko-core:undefined"
    // and conversely the remaining modules…
}
```