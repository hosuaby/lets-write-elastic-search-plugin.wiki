# Gradle build-tools

We will build our plugin using Gradle. It is also possible to do it using Maven (and this is not bad solution in itself), but Elasticsearch provides Gradle extention `org.elasticsearch.gradle:build-tools` that help to boostrap plugin easily.

Start by importing `build-tools` into your gradle project:

```gradle
buildscript {
    repositories {
        mavenCentral()
        mavenLocal()
        jcenter()
    }

    dependencies {
        classpath 'org.elasticsearch.gradle:build-tools:7.6.1'
    }
}
```

After configure your project:

```gradle
group = 'io.hosuaby'
version = '0.0.0'

apply plugin: 'java'
apply plugin: 'elasticsearch.esplugin'  // apply esplugin

sourceCompatibility = JavaVersion.VERSION_13
targetCompatibility = JavaVersion.VERSION_13
```

Configure `esplugin`:

```gradle
// License of this project
licenseFile = rootProject.file('LICENSE')

// Copyright notices
noticeFile = rootProject.file('NOTICE')

// Configure esplugin
esplugin {
    name 'null-plugin'
    description 'The minimal working plugin for Elasticsearch'
    classname 'io.hosuaby.elasticsearch.NullPlugin'
}

// TODO: enable tests when you have them
test.enabled = false
integTestRunner.enabled = false

// Logger check does not run on jdk 11+ bytecode.
loggerUsageCheck.enabled = false

// Enable it if you include license headers in all your source files
licenseHeaders.enabled = false
```

Check the full example of [build.gradle](https://github.com/hosuaby/lets-write-elastic-search-plugin/blob/master/null-plugin/build.gradle).

# Plugin abstract class