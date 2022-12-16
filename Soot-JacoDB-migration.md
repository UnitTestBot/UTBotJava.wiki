# Soot → JacoDB migration

# The document will be moved to JacoDB repo. This version is only for review. To be deleted from here.

Terminology:

|                                                                                                                                              | Soot                       | JacoDB               |
|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|----------------------|
| [Bytecode storage](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#create-storage)                                                 | -                          | `JacoDB`             |
| [Scope of visible classes](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#create-storage)                                         | `Scene`                    | `JcClasspath`        |
| [Class](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#find-class)                                                                | `SootClass`                | `JcClassOrInterface` |
| Class method                                                                                                                                 | `SootMethod`               | `JcMethod`           |
| Class field                                                                                                                                  | `SootField`                | `JcField`            |
| Type (with generics substitution)                                                                                                            | -                          | `JcJvmType`          |
| [Three-address bytecode representation](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#get-three-address-bytecode-representation) | `JimpleBody`               | `JcRawInstList`      |
| [Control flow graph](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#get-control-flow-graph)                                       | `ClassicCompleteUnitGraph` | `JcGraph`            |
| [Class hierarchy](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#hierarchy)                                                       | `Hierarchy`                | `HierarchyExt`       |
| [Call graph](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#call-graphusages)                                                     | `CallGraph`                | `UsagesExt`          |

# Recommendations

1. Remember to close the resource: `JcClasspath`, `JacoDB`.
2. Creating classpath is a heavy operation involving I/O. All the JAR files or folders passed to a classpath are checked. We check:
   * whether they have been processed already,
   * whether they have been changed since having been processed before,
   * whether they are being processed right now as they have not been processed already.
As a result, the code should try to reuse a classpath instance. After that, we recommend to call the `close` method as JacoDB is able to delete the processed resources which seem to be out of date with regard to the file system.
3. If there is a chance that the code calls for class hierarchies, then it's better to install the `InMemoryHierarchy` feature.
4. Use persisted data in the file system if your code base is huge enough or if living after the process restart is possible.
5. Install only those features that are required for this database.

# Operations

### Create storage

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
// points to specific runtime version
G.v().initJdk(new G.JreInfo(location, version)); 
Options options = Options.v();
options.set_soot_classpath(files);
Scene.v().loadNecessaryClasses();
PackManager.v().runPacks();
```
</td>
<td>

```kotlin
val db = jacodb {
    // points to specific runtime version
    useJavaRuntime(runtimeFolder)
    // jars to process
    loadByteCode(listOf(jar1, jar2))
    // persist all information to improve performance between restarts
    persistent(location = "/home/user/jcdb.db", clearOnStart = false)
}
val classpath = db.classpath(listOf(jar1))

```
</td>
</tr>
</table>

### Find class

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
SootClass clazz = Scene.v().getSootClass("java.lang.String");
```
</td>
<td>

```kotlin
val clazz = classpath.findClassOrNull("java.lang.String")
```
</td>
</tr>
</table>


### Get three-address bytecode representation

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
SootClass clazz = Scene.v().getSootClass("java.lang.String");
clazz.getMethod("length", Lists.emptyList()).retrieveActiveBody()
```
</td>
<td>

```kotlin
val clazz = classpath.findClassOrNull("java.lang.String") ?: throw  IllegalStateException()
classpath.findMethod("length").instructionList()
```
</td>
</tr>
</table>

### Get control flow graph

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
new ClassicCompleteUnitGraph(sootMmthod.getActiveBody());
```
</td>
<td>

```kotlin
val cfg = jcMethod.instructionList().graph()
```
</td>
</tr>
</table>


### Get hierarchy

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
Hierarchy h = new Hierarchy();
h.getDirectSubclassesOf(clazz);
h.getDirectSubinterfacesOf(clazz);
```
</td>
<td>

```kotlin
val db = jacodb {
    // highly recommend to install this extension
    install(InMemoryHierarchy)
}

val ext = classpath.hierarchyExt()
ext.findSubClasses(clazz, allHierarchy = true)
ext.findOverrides(method)
```
</td>
</tr>
</table>

### Get call graph or usages

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
CallGraph cg = new CallGraph();
cg.edgesInto(edge);
cg.edgesOutOf(edge);
```
</td>
<td>

```kotlin
val db = jacodb {
    // highly recommend to install InMemoryHierarchy extension
    install(Usages, InMemoryHierarchy)
}

val ext = classpath.usagesExt()
ext.findUsages(field, FieldUsageMode.READ)
ext.findUsages(field, FieldUsageMode.WRITE)
ext.findUsages(method)
```
</td>
</tr>
</table>
