* [Explore test suites](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#explore-test-suites)
   * [View clustered tests](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#view-clustered-tests)
   * [Read test descriptions](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#read-test-descriptions)
      * [Javadoc comment](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#javadoc-comment)
      * [Testing framework annotations](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#testing-framework-annotations)
      * [Test method name](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#test-method-name)
* [Run tests and view coverage](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#run-tests-and-view-coverage)
* [Get SARIF reports](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#get-sarif-reports)
   * [What is SARIF?](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#what-is-sarif)
   * [How to get SARIF report in UnitTestBot](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#how-to-get-sarif-report-in-unittestbot)
   * [How to inspect errors with SARIF report visualizer](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#how-to-inspect-errors-with-SARIF-report-visualizer)

## Explore test suites

### View clustered tests

If generating summaries is [enabled](https://github.com/UnitTestBot/UTBotJava/wiki/Fine-tune-test-generation#enable-summaries-generation) in UnitTestBot settings, you have the generated tests clustered into suites. Analyze these suites to see failing tests, explicitly thrown exceptions, and successful executions.

These suites are marked as _regions_ in the test source code (see cluster comments in the [picture](https://github.com/UnitTestBot/UTBotJava/wiki/Get-use-of-test-results#read-test-descriptions) below). To view all 
the suites at 
once and navigate between 
them, press **Alt+7** to open the **Structure** tool window.

The typical suites are:

* _Symbolic execution engine_,
* _Fuzzer_,
* _Other_

each divided into:

* _Successful executions_
* _Explicitly thrown unchecked exceptions_
* _Error suite_

Find the example below:

[[/images/get-use-of-test-results/structure.PNG|Clustered tests]]

Dive into these suites to find test methods with detailed descriptions.

### Read test descriptions

[[/images/get-use-of-test-results/test-descriptions-with-clusters.png|Test description]]

Each test contains:

#### Javadoc comment

Briefly describes a test execution path.

* See [Javadoc comment style](https://github.com/UnitTestBot/UTBotJava/wiki/Fine-tune-test-generation#javadoc-comment-style) for configuring the **Plain 
  text** or **Structured via custom Javadoc tags** view.

[[/images/get-use-of-test-results/with-or-without-custom-javadoc.png|Plain text or structured with custom Javadoc tags]]

* [Render Javadoc comments](https://www.jetbrains.com/help/idea/working-with-code-documentation.html#toggle-rendered-view) to get more clear and structured view.

[[/images/get-use-of-test-results/rendered-or-not.png|Rendered or not]]

* Jump to the method-under-test right from the comment.

#### Testing framework annotations

Provide a super short test method description inside:

* For JUnit 5: `@DisplayName("<short description>")`
* For TestNG: `@Test(description = "<short description>")`<br>
(For JUnit 4 there are no descriptions right in the annotations.)

   _**Disabled (or sandboxed) tests**_

   Sometimes the tests with the _@Disabled_ annotation and a stack trace appear in the output:

   ```@Disabled("Disabled due to sandbox")```

   Keep calm: it is a feature, not a bug. These tests were sandboxed, i.e. interrupted, because they tried to execute potentially unsafe code.

   The most commonly forbidden actions are:
   * working with files (read, write, create, delete),
   * connecting to sockets,
   * invoking ```System.exit()```,
   * accessing system properties or JVM properties,
   * using _Reflection_.

   You can **add permissions** in ```~\.utbot\sandbox.policy```. Create this file manually.

   You can refer to the [Full list of permissions](https://docs.oracle.com/javase/1.5.0/docs/guide/security/spec/security-spec.doc3.html).

   If you are sure you want the code to be executed as is (**including the unsafe operations!**) you can **turn sandboxing off**: add ```AllPermission```  to ```~\.utbot\sandbox.policy```. Be careful!

   If you remove the _@Disabled_ annotation and run the test, it will be run without creating a sandbox.

#### Test method name

Usually looks like ```testMethodUnderTestName```. Sometimes it is accompanied by explanatory supplements: e.g., 
```ByFuzzer```, ```ReturnsOneWithCornerCase```, or others.

### Run tests and view coverage

There are multiple ways to [run tests](https://www.jetbrains.com/help/idea/performing-tests.html) and [view coverage](https://www.jetbrains.com/help/idea/code-coverage.html) in IntelliJ IDEA. All of them apply to UnitTestBot results — feel free to choose any.

[[/images/get-use-of-test-results/coverage.PNG|Showing coverage]]

If you are not satisfied with coverage, try to [Experiment with test generation](https://github.com/UnitTestBot/UTBotJava/wiki/Fine-tune-test-generation#experiment-with-test-generation-to-reach-higher-coverage).

### Get SARIF reports

#### What is SARIF?

It is the _Static Analysis Results Interchange Format_ — a standard, JSON-based format for the output of static analysis tools.

Every static analysis tool has its own output format, and these formats usually have little in common. SARIF provides a universal output format, which makes it possible to create common tooling, such as viewers, bug filers, metrics calculators, etc.

For more information, please refer to [SARIF Tutorials](https://github.com/microsoft/sarif-tutorials/blob/main/README.md).

#### How to get SARIF report in UnitTestBot

By default, UnitTestBot creates a SARIF report for each test generation.

_Note:_ if you enable **Parameterized tests** in the **Generate Tests with UnitTestBot** window, SARIF report is unavailable for now.

You can find SARIF reports in the ```resources``` directory near **Test sources root**.

[[/images/get-use-of-test-results/sarif-location.PNG|Showing SARIF report location]]

#### How to inspect errors with SARIF report visualizer

If test generation reveals errors in your code, they are registered in the SARIF report. IntelliJ IDEA 
automatically opens the **Problems** tool window showing the detected errors.

In **Problems**:

* click each error and press the buttons with a yellow light bulb to **View generated test** or **Analyze stack trace**,
* double-click the error to navigate to a corresponding fragment in your source code.

[[/images/get-use-of-test-results/problems.PNG|Detected errors shown in the Problems tool window]]