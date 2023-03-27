UnitTestBot works with Windows, Linux, and macOS. In most cases, you should not worry about the compatibility with your operational system.

### To generate tests with UnitTestBot:

You have to install IntelliJ IDEA: for compatibility, see [UnitTestBot on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/19445-unittestbot/versions).<br>
It is OK to have JDK 8 or later installed.

### To contribute to UnitTestBot project:
You have to **install**

- IntelliJ IDEA (for compatibility, see [UnitTestBot on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/19445-unittestbot/versions));

- JDK 11;

- Kotlin 1.7.0 or later.

You also need to **configure development environment**:

- ```JAVA_HOME``` environment variable should contain the path to JDK 11 installation directory.

- ```PATH``` environment variable should contain the path to the ```bin``` folder of JDK 11 installation directory.

- ```KOTLIN_HOME``` environment variable should contain the path to the ```kotlinc``` folder of Kotlin (1.7.0 or later) installation directory.

- Project SDK should be set to JDK 11:

In you IntelliJ IDEA, click **File** > **Project Structure**, choose **Project Settings** > **Project** and set 
**SDK** to JDK 11.

[[/images/check-sys-req/project-sdk.PNG|Project SDK]]

- Gradle SDK should be set to JDK 11:

In your IntelliJ IDEA, click **File** > **Settings**, choose **Build, Execution, Deployment** > **Build Tools** > 
**Gradle** and set **Gradle&nbsp;JVM** to JDK 11.

[[/images/check-sys-req/gradle-sdk.PNG|Gradle SDK]]

_Note:_ if the environment variables lead to unsupported JDK or Kotlin versions, you won't be able to build the UnitTestBot project.