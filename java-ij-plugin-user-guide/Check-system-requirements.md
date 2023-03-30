UnitTestBot works with Windows, Linux, and macOS. Usually, you should not worry about the compatibility with your operational system.

### To generate tests with UnitTestBot:

You have to install IntelliJ IDEA: for compatibility, see [UnitTestBot on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/19445-unittestbot/versions).<br>
UnitTestBot supports JDK 1.8–17.

### To contribute to UnitTestBot project:
You have to **install**

- IntelliJ IDEA (for compatibility, see [UnitTestBot on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/19445-unittestbot/versions));

- JDK 17 (or you can use JBR17);

- Kotlin 1.7.0 or later.

You also need to **configure development environment**:

- ```JAVA_HOME``` environment variable should contain the path to JDK 17 installation directory.

- ```PATH``` environment variable should contain the path to the ```bin``` folder of JDK 17 installation directory.

- ```KOTLIN_HOME``` environment variable should contain the path to the ```kotlinc``` folder of Kotlin (1.7.0 or later) installation directory.

- Project SDK should be set to JDK 17:

In you IntelliJ IDEA, click **File** > **Project Structure**, choose **Project Settings** > **Project** and set 
**SDK** to JDK 17.<br>
Make sure the **Language level** is still set to **8**.

[[/images/check-sys-req/project-sdk.PNG|Project SDK]]

- Gradle SDK should be set to JDK 17:

In your IntelliJ IDEA, click **File** > **Settings**, choose **Build, Execution, Deployment** > **Build Tools** > 
**Gradle** and set **Gradle&nbsp;JVM** to JDK 17.

[[/images/check-sys-req/gradle-sdk.PNG|Gradle SDK]]

_Note:_ if the environment variables lead to unsupported JDK or Kotlin versions, you won't be able to build the UnitTestBot project.