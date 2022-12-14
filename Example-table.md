## Raw instruction list API

`JcRawInstList` represents a raw list representation of 3-address Java bytecode instructions. "Raw" means that 
this representation does not depict information about
types and control flow of the program. This representation is one-to-one
matching of JVM bytecode instructions to the list of 3-address instructions.

The base class of this representation is `JcRawInstList`. It produces a list-like
collection of instructions, so you can modify this list, iterate over instructions or access them by
index.

### 3-address instructions

`JcRawInst` is the base interface for the raw instructions. All instructions are identified
by the object, they are not comparable using `equals`.

List of `JcRawInst` implementations:

| `JcRawInst` implementation                      | Instruction                                                                                                                                                                                                                                                                                                                            |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `JcAssignInst`                                  | Assignment instruction. Left-hand side of the instruction can only be `JcRawValue`, right-hand side can be any expression (`JcRawExpression`).                                                                                                                                                                                         |
| `JcRawEnterMonitorInst`, `JcRawExitMonitorInst` | Monitor instructions that correspond directly to their existing analogs. The `monitor` property can only be `JcRawSimpleValue`.                                                                                                                                                                                                        |
| `JcRawCallInst`                                 | Call instruction representing a method that does not save its return variable to any local variable. Method calls that return a value are represented via `JcRawAssignInst`.                                                                                                                                                           |
| `JcRawLabelInst`                                | Label instruction — used to mark some program points in the code. Mainly required to be used in the branching instructions. A label is identified by name, all the references to a label are represented via `JcRawLabelRef` class.                                                                                                    |
| `JcRawReturnInst`                               | Return instruction. The `returnValue` property is `null` when a method does not return anything.                                                                                                                                                                                                                                       |
| `JcRawThrowInst`                                | Throw instruction.                                                                                                                                                                                                                                                                                                                     |
| `JcRawCatchInst`                                | Catch instruction that represents an entry for a `try-catch` block in the code. Does not map directly to a bytecode instruction, but represents a `TryCatchBlock` of a method. Stores a value that corresponds to a caught `throwable`exception and a range of the instructions that it catches from `startInclusive until endExclusive`. |
| `JcRawGotoInst`                                 | Jump instruction.                                                                                                                                                                                                                                                                                                                      |
| `JcRawIfInst`                                   | Conditional jump instruction. The condition of the instruction should necessarily be `JcRawConditionExpr`, because not all the conditional expressions that we use in higher-level programming languages can be easily expressed in JVM bytecode.                                                                                      |
| `JcRawSwitchInst`                               | Switch instruction — a combined representation of `LookupSwitch` and `TableSwitch` bytecode instructions.                                                                                 |

### Raw expressions

`JcRawExpr` is a base interface for all the expression types and value types that can be
expressed in JVM bytecode. `JcRawExpr` stores its type as a `TypeName` object which is just a Java type name 
represented as a string (that's why it is "raw"). 

List of `JcRawExpr` implementations:

<table>
  <tr>
    <th><code>JcRawExpr</code> implementation</th>
    <th>Expression</th>
  </tr>
  <tr>
    <td><code>JcRawBinaryExp</code>:</td>
    <td>Binary expression, implementations implement all the arithmetic expressions (e.g. `JcRawAdd`, `JcRawMul` etc.), conditional expressions (`JcRawEq`, `JcRawGt` etc.), logical expressions (`JcRawAnd`, `JcRawOr`, `JcRawXor`).</td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawConditionExpr</code></li></ul></td>
    <td>Conditional expressions, that can be used as a condition in <code>JcRawIfInst</code>.</td>
  </tr>
  <tr>
    <td><code>JcRawLengthExpr</code></td>
    <td>Array length expression.</td>
  </tr>
  <tr>
    <td><code>JcRawNegExpr</code></td>
    <td>Negation expression.</td>
  </tr>
  <tr>
    <td><code>JcRawCastExpr</code></td>
    <td>Cast expression. Can be used to cast both reference types and primitive types.</td>
  </tr>
  <tr>
    <td><code>JcRawNewExpr</code></td>
    <td>New expression, creates a single object.</td>
  </tr>
  <tr>
    <td><code>JcRawNewArrayExpr</code></td>
    <td>New array expression, creates a (multi)array of a given type.</td>
  </tr>
  <tr>
    <td><code>JcRawInstanceOfExpr</code></td>
    <td><code>Instanceof</code> check.</td>
  </tr>
  <tr>
    <td><code>JcRawCallExpr</code>:</td>
    <td>Method call expression.</td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawDynamicCallExpr</code></li></ul></td>
    <td><code>invokedynamic</code> instruction representation, preserves all the info</td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawVirtualCallExpr</code></li></ul></td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawInterfaceCallExpr</code></li></ul></td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawStaticCallExpr</code></li></ul></td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawSpecialCallExpr</code></li></ul></td>
  </tr>
  <tr>
    <td><code>JcRawValue</code>:</td>
    <td>Representation of a single value.</td>
  </tr>  
  <tr>
    <td><ul><li><code>JcRawSimpleValue:</code></li></ul></td>
    <td>Representation of a simple value that does not have any sub-values.</td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawThis</code></li></ul></li></ul></td>
    <td></td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawArgument</code></li></ul></li></ul></td>
    <td></td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawLocal</code></li></ul></li></ul></td>
    <td></td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawConstant</code></li></ul></li></ul></td>
    <td></td>
  </tr>
  <tr>
    <td><ul><li><code>JcRawComplexValue:</code></li></ul></td>
    <td>RComplex value that has a sub-values.</td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawFieldRef</code></li></ul></li></ul></td>
    <td>Field reference. Can be used both as a field read access (e.g. `a = x.y`) and field store access (e.g. `x.y 
= a`)</td>
  </tr>
  <tr>
    <td><ul style="list-style-type: none"><li><ul><li><code>JcRawArrayAccess</code></li></ul></li></ul></td>
    <td>Array element reference. Can be used both as an array read access (e.g. `a = x[y]`)
      and array store access (e.g. `x[y] = a`)</td>
  </tr>
</table>

To get a 3-address instruction list representation of a method you need to call `JcMethod::instructionList`.
Instruction list building requires a `JcClasspath`, because some stages require use of subtyping information.

### Some implementation details of instruction list construction

`RawInstListBuilder` is used to build a `JcRawInstList` from bytecode representation (i.e. from `MethodNode`).
To build an instruction list representation, `MethodNode` **should** contain frame information (i.e. `FrameNode`'s)
and **should not** contain any `JSR` (jump subroutine) instructions. Thus, each time a `ClassNode` is
created, we invoke `ClassNode.computeFrames()` extension function that computes frame information
for each method. `computeFrames` function uses ASM functionality for computing frames: converts
the class node back to bytecode using `ClassWriter` (which actually performs frame computing during
the conversion) and reads that bytecode again using `ClassReader`. This is not the most effective way of
doing things, but the easiest one: manually computing frames is quite hard.
Another thing is inlining `JSR` instructions. We do this by calling `MethodNode.jsrInlined` extension that
returns a new `MethodNode` instance. It uses ASM `JSRInlinerAdapter` utility to create new method node with
inlined jsr's.

`RawInstListBuilder` converts JVM bytecode instruction list into a 3-address instruction list. Most of
the coversion process is simple: bytecode instructions match one-to-one to 3-addr expressions and instructions.
The most complex part is frame merging. JVM frame describes the state of the virtual machine at each instruction:
declared local variables and stack state. When an instruction has multiple predecessors we need to merge several
incoming frames into one. Sometimes JVM adds a special frame node before an instruction to describe how the
frame should look like after merging. Frame merging process can be divided into four situations:

* There is only one incoming frame, and it is fully defined (i.e. we already collected all the frame information)
  when converting previous stages. In that case everything is quite simple, we can just copy the frame info.
  However, we can also refine type information for local variables. Consider following bytecode:

```
NEW java/lang/ArrayList
ASTORE 0
...
FRAME FULL [ java/lang/List ]
...
NEW java/lang/LinkedList
ASTORE 0
```

When converting first two instructions, we created a local variable `%0` for cell 0 with type `java.lang.ArrayList`.
However, when converting frame information we found that JVM considers the type of cell 0 to be `java.lang.List`
and then uses cell 0 to store other implementations of Java List. We can refine the type of `%0` to be
`java.lang.List` and then replace all the occurrences of `%0` with the new version. That is performed by
using `localTypeRefinement` property of `RawInstListBuilder` and `ExprMapper` utility class.

* There is only one incoming frame, and it is not yet defined. It is a rare case, but it can happen is
  situation like:

```
GOTO L2
L1
FRAME FULL [ java/lang/List ]
...
GOTO L3
L2
...
GOTO L1
L3
RETURN
```

In this situation we use frame info to create a new local variable with the defined type and remember to
add an assignment that will assign out new variable a correct value in predecessor. It is performed in the
end by using `laterAssignments` and `laterStackAssignments` maps and `buildRequiredAssignments` function. The
process is similar for both stack variables and local variables.

* There are several predecessor frames and all of them are defined (e.g. merge after if - else block). In
  that case we create a new local variable with the defined type in current frame and add necessary assignments
  into the predecessor blocks.

* There are several predecessor frames and not all of them are defined (e.g. merge in the loop header).In
  that case we create a new local variable with the defined type in current frame, add necessary assignments
  into the predecessor blocks, and remember to add the required assignments to undefined predecessor blocks
  in the end.

`RawInstListBuilder` also performs the simplification of the resulting instruction list. This process is
required because the construction process naturally introduces a lot of redundancy in the instruction list.
The main stages of simplification are:
* Deleting repeated assignments inside a basic block.
* Deleting declarations of unused variables.
* Deleting declarations of mutually dependent unused variables (e.g. `a = b` and `b = a`).
* Simple unit propagation.
* Type normalization using `JcClasspath`.

## Visitor API

We also provide a visitor API for traversing and modifying `JcRawInstList`. Visitors have a standard
interface, they can be invoked using an `accept` method on instructions and expressions:
```
val a = jcRawInst.accept(MyInstVisitor())
val b = jcRawExpr.accept(MyExprVisitor())
```

We also provide a "functional"-like extensions for applying visitors to `JcRawInstList`:
* `filter(visitor: JcRawInstVisitor<Boolean>): JcRawInstList`
* `filterNot(visitor: JcRawInstVisitor<Boolean>): JcRawInstList`
* `map(visitor: JcRawInstVisitor<JcRawInst>): JcRawInstList`
* `mapNotNull(visitor: JcRawInstVisitor<JcRawInst?>): JcRawInstList`
* `flatMap(visitor: JcRawInstVisitor<Collection<JcRawInst>>): JcRawInstList`
* `apply(visitor: JcRawInstVisitor<Unit>): JcRawInstList`
* `applyAndGet(visitor: T, getter: (T) -> R): R`
* `collect(visitor: JcRawInstVisitor<T>): Collection<T>`

`jcdb-core` provides a number of utility visitors for working with the instruction list:
* `ExprMapper(val mapping: Map<JcRawExpr, JcRawExpr>)` &mdash; Traverses an instruction list
  and replaces all occurrences of expressions from `mapping` to the corresponding property.
* `FullExprSetCollector()` &mdash; Collects **all** the expressions that occur in a given object
  (instruction list, single instruction or an expression).
* `InstructionFilter(val predicate: (JcRawInst) -> Boolean)` &mdash; Filters the instructions by
  a given predicate.

`JcRawInstList` can be converted back to the ASM `MethodNode` using `MethodNodeBuilder.build()`
method. The conversion process is pretty straightforward and does not require any additional
comments.

## Examples

#### Block graph for binary search implementation with try-catch

<img src="https://raw.githubusercontent.com/UnitTestBot/jacodb/main/docs/svg/graph-IRExamples-runBinarySearchIterativelyTryCatch-3.svg" alt="Block graph">

#### Control Flow graph for binary search implementation with try-catch

<img src="https://raw.githubusercontent.com/UnitTestBot/jacodb/main/docs/svg/block-graph-IRExamples-runBinarySearchIterativelyTryCatch-3.svg" alt="Control Flow graph">
