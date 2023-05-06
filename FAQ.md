### I cannot see the test run button in the editor gutter, why?

Only the files which are in the `test` scope will have the run button in the editor. Here is how you can configure the `test` scope for different kinds of projects:

|Project Kind|Configuration|
|---|---|
|Maven projects|Use [`<testSourceDirectory/>`](https://maven.apache.org/pom.html#Build_Element) to configure the test source paths. Default is `src/test/java`.|
|Gradle projects|Use [`sourceSets`](https://docs.gradle.org/current/userguide/java_plugin.html#source_sets) to configure the test source paths. Default is `src/test/java`.|
|Eclipse projects|All the source files will be treated as testable files.|
|[Invisible projects](https://code.visualstudio.com/docs/java/java-project#_standalone-java-file-support)|All the source files will be treated as testable files.|

> Note: Files that do not belong to the current workspace will be ignored.
