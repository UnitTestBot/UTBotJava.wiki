# Troubleshooting

Here is the list of known but unsolved UnitTestBot Java problems with workarounds:
<!-- TOC -->
* [JDK 17: successful symbolic executions fail due to failing utility methods](#jdk-17-successful-symbolic-executions-fail-due-to-failing-utility-methods)
* [JDK 17: UnitTestBot Java tries to mock unexported packages and creates uncompilable tests](#jdk-17-unittestbot-java-tries-to-mock-unexported-packages-and-creates-uncompilable-tests)
<!-- TOC -->

## JDK 17: successful symbolic executions fail due to failing utility methods

**Problem details:**

The symbolic execution engine in UnitTestBot Java may generate tests that should pass, but they fail.
The reason is that sometimes UnitTestBot Java cannot build an _Object_ without using _Reflection_. 
_Reflection_ methods using `setAccessible` are forbidden in JDK 17 or later, so the `UtUtils` methods using 
`setAccessible` do not work, and successful executions fail.

See an example in the [issue](https://github.com/UnitTestBot/UTBotJava/issues/2026).

**Solution:**

Add the keys to the test run configuration:
1. Choose **Edit Configurations**.
2. In **Run/Debug Configurations**, choose the required test run configuration.
3. Choose to **Modify options** and **Add VM options**.
4. For **VM options**, add the following keys:<br>
`--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED`

[[/images/troubleshooting/tr-edit-run-config.PNG|Adding keys to test run configuration]]

## JDK 17: UnitTestBot Java tries to mock unexported packages and creates uncompilable tests

**Problem details:**

Using JDK 17, UnitTestBot Java tries to create `mockStatic(sun.net.util.IPAddressUtil.class)` for the code working 
with network. `IPAddressUtill` is not exported from JDK module, so the resulting tests are not compilable.

See an example in the [issue](https://github.com/UnitTestBot/UTBotJava/issues/2070).

**Solution:**

Add the following key to the test run configuration (see the [related solution](#jdk-17-successful-symbolic-executions-fail-due-to-failing-utility-methods)):<br>
`--add-exports java.base/sun.net.util=ALL-UNNAMED`


