# Kotlin code performance

Kotlin specific performance pitfalls with jPinpoint rules. Many Java pitfalls apply to Kotlin too, see [JavaCodePerformance.md](JavaCodePerformance.md).

#### KP01

**Observation: An array is passed with the spread operator to a vararg parameter.**  
Example:

```kotlin
fun take(vararg names: String) {}

fun bad(names: Array<String>) {
    take(*names)
}
```

**Problem:** The spread operator copies the whole array on each call.  
**Solution:** Avoid the vararg: accept a `List` or an `Array` parameter. The compiler does not copy an array that is created in the call itself, like `take(*arrayOf(a, b))` or `*intArrayOf(1, 2)`.  
**Rule name:** AvoidSpreadOperator  
**Note:** The array creation functions are recognized by name. Similar to detekt rule *SpreadOperator*.

#### KP02

**Observation: An array with a primitive element type is declared as `Array<Int>`, `Array<Long>`, `Array<Double>`, etc.**  
Example:

```kotlin
private val ints: Array<Int> = arrayOf(1, 2)
```

**Problem:** Each element is a boxed object: more memory, more garbage collection and an extra indirection on each access.  
**Solution:** Use `IntArray`, `LongArray`, `DoubleArray`, etc. when the elements are never null:

```kotlin
private val ints: IntArray = intArrayOf(1, 2)
```

**Rule name:** AvoidBoxedPrimitiveArray  
**Note:** The element types are recognized by name. A nullable element type like `Array<Int?>` is not reported, it needs the boxes. Similar to detekt rule *ArrayPrimitive*.

#### KP03

**Observation: `filter` is directly followed by `count()`, `first()`, `firstOrNull()`, `last()`, `lastOrNull()`, `single()`, `singleOrNull()`, `any()` or `none()`.**  
Example:

```kotlin
val bad = list.filter { it > 1 }.count()
```

**Problem:** On a collection `filter` creates a new list with all matching elements, only to look at it.  
**Solution:** Pass the predicate to the operation:

```kotlin
val good = list.count { it > 1 }
```

**Rule name:** AvoidFilterBeforeTerminalOperation  
**Note:** Needs PMD 7.28 or later, the receiver type is checked: a `Sequence` is not reported. Similar to detekt rule *UnnecessaryFilter*.

#### KP04

**Observation: Three or more collection operations are chained, like `map`, `filter`, `flatMap`, `sorted`, `distinct`, `take` and `drop`.**  
Example:

```kotlin
val bad = list.map { it + 1 }.filter { it > 2 }.map { it * 2 }
```

**Problem:** Each operation on a collection creates a new intermediate list that is used only once.  
**Solution:** Start the chain with `asSequence()`: the operations then run per element without intermediate lists. Finish with `toList()` or another terminal operation:

```kotlin
val good = list.asSequence().map { it + 1 }.filter { it > 2 }.map { it * 2 }.toList()
```

**Rule name:** UseSequenceForChainedOperations  
**Note:** Needs PMD 7.28 or later. For small collections the difference is small. Operations after `asSequence()` are not counted, and a chain on a `Sequence` is not reported. Similar to detekt rule *CouldBeSequence*.

#### KP05

**Observation: `flatMap { .. }.size` or `flatMap { .. }.count()`.**  
Example:

```kotlin
val bad = lists.flatMap { it }.size
```

**Problem:** `flatMap` creates a list of all elements, only to count them.  
**Solution:** Sum the sizes:

```kotlin
val good = lists.sumOf { it.size }
```

**Rule name:** AvoidFlatMapSize  
**Note:** Needs PMD 7.28 or later. Similar to detekt rule *UseSumOfInsteadOfFlatMapSize*.

#### KP06

**Observation: A primitive array is created with a lambda that returns the default value, like `IntArray(10) { 0 }`.**  
**Problem:** The lambda runs a loop that writes the default value into each element, while the array already has that value.  
**Solution:** Leave out the lambda:

```kotlin
val good = IntArray(10)
```

**Rule name:** AvoidDefaultInitLambdaOnPrimitiveArray  
**Note:** Needs PMD 7.28 or later. Similar to detekt rule *UnnecessaryInitOnArray*.

#### KP07

**Observation: `forEach` is called on a range, like `(0..n).forEach { .. }`.**  
**Problem:** `forEach` on a range iterates with an `Iterator` and boxes each element, while the `for` loop is compiled to a plain counting loop.  
**Solution:** Use a `for` loop:

```kotlin
for (i in 0..n) {
    println(i)
}
```

**Rule name:** AvoidForEachOnRange  
**Note:** Needs PMD 7.28 or later. Similar to detekt rule *ForEachOnRange*.

#### KP08

**Observation: A boxed object is created only to call `toString()`, like `java.lang.Integer(i).toString()`.**  
**Problem:** A temporary object is created and then thrown away.  
**Solution:** Use the primitive directly: `i.toString()`.  
**Rule name:** AvoidTemporaryInstantiationForToString  
**Note:** Needs PMD 7.28 or later. Similar to detekt rule *UnnecessaryTemporaryInstantiation*.
