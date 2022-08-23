<!---
name: CI in UTBot Java
route: /docs/java/ci/ci-in-utbot-java
parent: Documentation
menu: CI
description: CI processes description
--->

# CI features

UTBot Java offers contributors bunch of workflows e.g., the workflow _building the project and running tests_, the workflow _archiving plugin and CLI_.

The main CI features in UTBot Java:
* reproducible environment
* available monitoring processes

## Reproducible environment

Depending on the resources where you are intended to build and test software environment will be different. The key goal is to provide the same environment on different resources. To do that we use Docker images with appropriate software, environment variables and OS settings.

Crucial CI workflows run in those docker containers thus you can reproduce the environment locally. The environment can be used for running tests or for debugging ([see detailed information](https://github.com/UnitTestBot/UTBotJava/wiki/docker-for-utbot-java)).

If you have any questions of where images are placed, how many they are, what software versions are used, visit [repository](https://github.com/UnitTestBot/infra-images) please (now is private, will be changed in the future), leave an issue with your questions or ask in DM.

## All stages Monitoring

Since the workflow has started you can get the access to the monitoring server. The server offers developers the following dashboards:

* **Node Exporter Full** - metrics of consuming the RAM, CPU, Network and other resources on the host
* **JVM dashboard** (don't forget to set job to `pushgateway`) - Java metrics
* **Test executor statistics*** - RAM consuming by Java processes
* **cAdvisor: container details*** - system resources consuming by certain container
* **cAdvisor: host summary*** - summarized system resources consuming by all containers

# Available workflows

<table>

<tr>
<td><b>Workflow name</b></td> <td><b>What it makes</b></td> <td><b>Triggers on</b></td>
</tr>

<tr>
<td>UTBot Java: build and run tests</td>
<td>Builds the project and runs tests for it</td>
<td>

```
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```
</td>
</tr>

<tr>
<td>[M] UTBot Java: build and run tests</td>
<td>Builds the project and runs tests for it</td>
<td>

```
on:
  workflow_dispatch:
    inputs:
      commit_sha:
        required: false
        type: string
        description: "Commit SHA (optional -- otherwise the last commit from the branch will be taken)"
```
</td>
</tr>

<tr>
<td>[M] Run chosen tests</td>
<td>Runs a single test or tests in chosen package/class</td>
<td>

```
on: 
  workflow_dispatch:
    inputs:
        project-name:
          type: choice
          description: "Project you want to run tests for."
          required: true
          default: utbot-framework
          options:
          - utbot-analytics
          - utbot-cli
          - utbot-core
          - utbot-framework-api
          - utbot-framework
          - utbot-fuzzers
          - utbot-gradle
          - utbot-instrumentation-tests
          - utbot-instrumentation
          - utbot-intellij
          - utbot-sample
          - utbot-summary
          - utbot-summary-tests
        tests-bunch-name:
          type: string
          required: true
          description: "{package-name}.{class-name-optional}.{test-name-optional}"
```
</td>
</tr>

<tr>
<td>Plugin and CLI: publish as archives</td>
<td>Archives plugin and CLI and stores them attached to the workflow run report</td>
<td>

```
on:
  push:
    branches: [main]
```
</td>
</tr>

<tr>
<td>[M] Plugin and CLI: publish as archives</td>
<td>Archives plugin and CLI and stores them attached to the workflow run report</td>
<td>

```
on: 
  workflow_call:
    inputs:
        version-postfix:
          type: string
          description: "It adds postfix (alpha or beta) to version (optional)."
          required: false
          default: no-postfix

  workflow_dispatch:
    inputs:
        version-postfix:
          type: choice
          description: "It adds alpha or beta postfix to version."
          required: true
          default: no-postfix
          options:
          - no-postfix
          - alpha
          - beta
```
</td>
</tr>

<tr>
<td>[M] Publish on GitHub Packages</td>
<td>Publishes artifacts such as <i>utbot-api</i>, <i>utbot-core</i>, <i>utbot-framework</i> etc on GitHub Packages</td>
<td>

```
on:
  workflow_dispatch:
    inputs:
      commit_sha:
        type: string
        required: true
        description: "commit SHA: e.g. cab4799c"
```
</td>
</tr>

</table>