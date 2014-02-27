Reference for Gradle!

#### Getting started with Gradle
Gradle can be downloaded from the [Gradle homepage](http://www.gradle.org/). Once dowloaded, follow the install instructions on the site. A Gradle wrapper can be included with projects, eliminating the need for downloading Gradle on a given machine. The wrapper will automatically download Gradle if it is not already present. 

The most basic Gradle build file will be called `build.gradle` and will have one line: `apply plugin: 'java'`. This plugin has all of the build tasks needed for a basic Java project. Other tasks can either be written explicitly or gotten through [other plugins](http://www.gradle.org/plugins). For example, you can specifiy: `apply plugin: 'war'` to add a task to package the built project into a WAR file.

#### Source Sets
New source directories can be added to a gradle project using the `sourceSets` closure. The following code will add the genSrc folder to the project tree and designate the 'build/generated-sources/folder' directory as a source folder.

```
sourceSets {
    genSrc {
        java {
            srcDir 'build/generated-sources/folder'
        }
    }
}
```












## Resources
| Description | URL |
| --- | --- |
| Gradle homepage | http://www.gradle.org/ |