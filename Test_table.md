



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
    <td>Complex value that has a sub-values.</td>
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