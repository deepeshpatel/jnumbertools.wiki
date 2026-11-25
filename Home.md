<h1><span>JNumberTools</span></h1><p><strong><span>JNumberTools</span></strong><span> is an open-source Java library for combinatorics and number theory. It provides permutations, combinations, Cartesian products, derangements, subsets, ranking and unranking algorithms, and mathematical utilities.</span></p><p><span>The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.</span></p><p><strong><span>Current release: 4.2.0</span></strong></p><ul><li><p><a href="https://github.com/deepeshpatel/jnumbertools"><span>GitHub Repository</span></a></p></li><li><p><a href="https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools"><span>Maven Central</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.2.0"><span>Release 4.2.0</span></a></p></li><li><p><a href="https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.2.0"><span>Javadocs</span></a></p></li></ul><div><hr></div><h2><span>Installation</span></h2><p><span>Add the following dependency to your project.</span></p><h3><span>Maven</span></h3><pre><code><span>&lt;dependency&gt;
    &lt;groupId&gt;io.github.deepeshpatel&lt;/groupId&gt;
    &lt;artifactId&gt;jnumbertools&lt;/artifactId&gt;
    &lt;version&gt;4.2.0&lt;/version&gt;
&lt;/dependency&gt;</span></code></pre><h3><span>Gradle</span></h3><pre><code><span>implementation 'io.github.deepeshpatel:jnumbertools:4.2.0'</span></code></pre><h3><span>SBT</span></h3><pre><code><span>libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "4.2.0"</span></code></pre><div><hr></div><h2><span>Quick Example</span></h2><p><span>JNumberTools uses builders to define combinatorial generators. Standard generator builders expose operations such as </span><code><span>lexOrder()</span></code><span>, </span><code><span>lexOrderMth(m, start)</span></code><span>, </span><code><span>byRanks(ranks)</span></code><span>, </span><code><span>choice(n, random)</span></code><span>, </span><code><span>sample(n, random)</span></code><span>, </span><code><span>count()</span></code><span> and </span><code><span>isEmpty()</span></code><span>.</span></p><p><span>The exact operations available depend on the generator. For example, the Compound Product and Lambda Engine expose lazy generation, counting and emptiness checks, while the pairwise Conditional Product also supports lexicographic and rank-based access.</span></p><p><strong><span>Conventional enumeration</span></strong><span> — generate every result in lexicographic order:</span></p><pre><code><span>var combinations = JNumberTools.combinations().unique(5, 3);

combinations.lexOrder().forEach(System.out::println);
combinations.count();   // 10</span></code></pre><p><strong><span>Direct access by rank</span></strong><span> — retrieve selected permutations without generating and skipping all preceding results:</span></p><pre><code><span>var permutations = JNumberTools.permutationsOf("A", "B", "C", "D", "E");

permutations.byRanks(List.of(
        BigInteger.ZERO,
        BigInteger.valueOf(50),
        BigInteger.valueOf(119)
)).forEach(System.out::println);</span></code></pre><p><span>Ranks are zero-based and use </span><code><span>BigInteger</span></code><span>, allowing direct access even when the total number of results is extremely large.</span></p><div><hr></div><h2><span>What's New in 4.2.0</span></h2><p><span>Version 4.2.0 extends conditional Cartesian product generation with multi-list entry points, compound Boolean conditions and a Lambda Engine.</span></p><h3><span>1. Multi-list Conditional Product</span></h3><p><span>The conditional product now supports passing multiple dimensions directly:</span></p><pre><code><span>var product = JNumberTools.cartesianProduct()
        .conditionalProductOf(os, browser, network)
        .when(browser).is("Safari").then(os).isOneOf("macOS")
        .when(network).is("4G").then(os).isNoneOf("Linux");</span></code></pre><p><span>The existing single-list entry point and </span><code><span>.and(...)</span></code><span> chaining remain available.</span></p><h3><span>2. Compound Product</span></h3><p><code><span>compoundProductOf(...)</span></code><span> supports triggers involving multiple dimensions and nested Boolean expressions using </span><code><span>Condition</span></code><span>.</span></p><pre><code><span>import static io.github.deepeshpatel.jnumbertools.generator.product.conditional.Condition.condition;

var trigger = condition(browser).is("Safari")
        .and(condition(os).is("Windows"))
        .or(condition(browser).is("Chrome")
        .and(condition(os).is("Linux")));

var products = JNumberTools.cartesianProduct()
        .compoundProductOf(os, browser, database)
        .when(trigger)
        .then(database).isNot("PostgreSQL");

products.count();
products.generate().forEach(System.out::println);</span></code></pre><h3><span>3. Lambda Engine</span></h3><p><code><span>withLambda(...)</span></code><span> allows application-specific predicates to be expressed as Java lambdas. The predicates are compiled into constraints when rules are added, rather than being evaluated repeatedly against every generated tuple.</span></p><pre><code><span>var products = JNumberTools.cartesianProduct()
        .withLambda(cores, memoryGb)
        .when(cores, memoryGb)
        .matches((c, m) -&gt; c * m &lt;= 256);

products.count();
products.generate().forEach(System.out::println);</span></code></pre><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md"><span>Cartesian Product Generators documentation</span></a><span> for the complete API, examples, supported operations and implementation limits.</span></p><div><hr></div><h2><span>Detailed Documentation</span></h2><p><span>The following documentation is maintained in the main repository and corresponds to the 4.2.0 release.</span></p><ol start="1"><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/permutations/README.md"><span>Permutation Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/derangements/README.md"><span>Derangement Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/combinations/README.md"><span>Combination Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/sets/README.md"><span>Set and Subset Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md"><span>Cartesian Product Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/ranking/README.md"><span>Ranking Algorithms</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/numbersystem/README.md"><span>Number System Algorithms</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/calculator/README.md"><span>Mathematical Calculator</span></a></p></li></ol><p><span>Additional documentation:</span></p><ul><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/ValidationRules.md"><span>Validation Rules</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/CHANGELOG.md"><span>Changelog</span></a></p></li></ul><div><hr></div><h2><span>Conditional Cartesian Products</span></h2><p><span>JNumberTools provides three approaches to conditional Cartesian product generation, depending on the nature of the constraints.</span></p>
API | Purpose
-- | --
conditionalProductOf(...) | Pairwise rules between two dimensions
compoundProductOf(...) | Compound triggers with nested AND/OR conditions
withLambda(...) | Application-specific predicates compiled into constraints

<p><span>The pairwise Conditional Product supports exact counting, lexicographic traversal, direct rank access, random choice and sampling over valid tuples, without generating and filtering the full Cartesian product.</span></p><p><span>The Compound Product and Lambda Engine support lazy generation, exact counting and emptiness checks. They deliberately expose a smaller set of terminal operations.</span></p><p><span>Refer to the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md"><span>Cartesian Product documentation</span></a><span> for examples and details.</span></p><div><hr></div><p><span>The library separates the construction of a combinatorial problem from the consumption of its results. A builder describes </span><em><span>what</span></em><span> to generate and, where applicable, which combinations are valid. Operations such as </span><code><span>lexOrder()</span></code><span>, </span><code><span>byRanks(...)</span></code><span>, </span><code><span>choice(...)</span></code><span> and </span><code><span>sample(...)</span></code><span> describe </span><em><span>how</span></em><span> to consume the results, without requiring the full result set to be materialized.</span></p><h2><span>Version</span></h2><p><span>This Wiki page describes </span><strong><span>JNumberTools 4.2.0</span></strong><span>.</span></p><p><span>For the latest source code, release information and future development, visit the </span><a href="https://github.com/deepeshpatel/jnumbertools"><span>GitHub repository</span></a><span>.</span></p># JNumberTools

**JNumberTools** is an open-source Java library for combinatorics and number theory. It provides permutations, combinations, Cartesian products, derangements, subsets, ranking and unranking algorithms, and mathematical utilities.

The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.

**Current release: 4.2.0**

- [[GitHub Repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools)
- [[Maven Central](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)
- [[Release 4.2.0](https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.2.0)](https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.2.0)
- [[Javadocs](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.2.0)](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.2.0)

---

## Installation

Add the following dependency to your project.

### Maven

```xml
<dependency>
    <groupId>io.github.deepeshpatel</groupId>
    <artifactId>jnumbertools</artifactId>
    <version>4.2.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.deepeshpatel:jnumbertools:4.2.0'
```

### SBT

```sbt
libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "4.2.0"
```

---

## Quick Example

JNumberTools uses builders to define combinatorial generators. Standard generator builders expose operations such as `lexOrder()`, `lexOrderMth(m, start)`, `byRanks(ranks)`, `choice(n, random)`, `sample(n, random)`, `count()` and `isEmpty()`.

The exact operations available depend on the generator. For example, the Compound Product and Lambda Engine expose lazy generation, counting and emptiness checks, while the pairwise Conditional Product also supports lexicographic and rank-based access.

**Conventional enumeration** — generate every result in lexicographic order:

```java
var combinations = JNumberTools.combinations().unique(5, 3);

combinations.lexOrder().forEach(System.out::println);
combinations.count();   // 10
```

**Direct access by rank** — retrieve selected permutations without generating and skipping all preceding results:

```java
var permutations = JNumberTools.permutationsOf("A", "B", "C", "D", "E");

permutations.byRanks(List.of(
        BigInteger.ZERO,
        BigInteger.valueOf(50),
        BigInteger.valueOf(119)
)).forEach(System.out::println);
```

Ranks are zero-based and use `BigInteger`, allowing direct access even when the total number of results is extremely large.

---

## What's New in 4.2.0

Version 4.2.0 extends conditional Cartesian product generation with multi-list entry points, compound Boolean conditions and a Lambda Engine.

### 1. Multi-list Conditional Product

The conditional product now supports passing multiple dimensions directly:

```java
var product = JNumberTools.cartesianProduct()
        .conditionalProductOf(os, browser, network)
        .when(browser).is("Safari").then(os).isOneOf("macOS")
        .when(network).is("4G").then(os).isNoneOf("Linux");
```

The existing single-list entry point and `.and(...)` chaining remain available.

### 2. Compound Product

`compoundProductOf(...)` supports triggers involving multiple dimensions and nested Boolean expressions using `Condition`.

```java
import static io.github.deepeshpatel.jnumbertools.generator.product.conditional.Condition.condition;

var trigger = condition(browser).is("Safari")
        .and(condition(os).is("Windows"))
        .or(condition(browser).is("Chrome")
        .and(condition(os).is("Linux")));

var products = JNumberTools.cartesianProduct()
        .compoundProductOf(os, browser, database)
        .when(trigger)
        .then(database).isNot("PostgreSQL");

products.count();
products.generate().forEach(System.out::println);
```

### 3. Lambda Engine

`withLambda(...)` allows application-specific predicates to be expressed as Java lambdas. The predicates are compiled into constraints when rules are added, rather than being evaluated repeatedly against every generated tuple.

```java
var products = JNumberTools.cartesianProduct()
        .withLambda(cores, memoryGb)
        .when(cores, memoryGb)
        .matches((c, m) -> c * m <= 256);

products.count();
products.generate().forEach(System.out::println);
```

See the [[Cartesian Product Generators documentation](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md) for the complete API, examples, supported operations and implementation limits.

---

## Detailed Documentation

The following documentation is maintained in the main repository and corresponds to the 4.2.0 release.

1. [[Permutation Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/permutations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/permutations/README.md)
2. [[Derangement Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/derangements/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/derangements/README.md)
3. [[Combination Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/combinations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/combinations/README.md)
4. [[Set and Subset Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/sets/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/sets/README.md)
5. [[Cartesian Product Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md)
6. [[Ranking Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/ranking/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/ranking/README.md)
7. [[Number System Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/numbersystem/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/numbersystem/README.md)
8. [[Mathematical Calculator](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/calculator/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/calculator/README.md)

Additional documentation:

- [[Validation Rules](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/ValidationRules.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/ValidationRules.md)
- [[Changelog](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/CHANGELOG.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/CHANGELOG.md)

---

## Conditional Cartesian Products

JNumberTools provides three approaches to conditional Cartesian product generation, depending on the nature of the constraints.

| API | Purpose |
|---|---|
| `conditionalProductOf(...)` | Pairwise rules between two dimensions |
| `compoundProductOf(...)` | Compound triggers with nested AND/OR conditions |
| `withLambda(...)` | Application-specific predicates compiled into constraints |

The pairwise Conditional Product supports exact counting, lexicographic traversal, direct rank access, random choice and sampling over valid tuples, without generating and filtering the full Cartesian product.

The Compound Product and Lambda Engine support lazy generation, exact counting and emptiness checks. They deliberately expose a smaller set of terminal operations.

Refer to the [[Cartesian Product documentation](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.2.0/docs/products/README.md) for examples and details.

---

The library separates the construction of a combinatorial problem from the consumption of its results. A builder describes *what* to generate and, where applicable, which combinations are valid. Operations such as `lexOrder()`, `byRanks(...)`, `choice(...)` and `sample(...)` describe *how* to consume the results, without requiring the full result set to be materialized.

## Version

This Wiki page describes **JNumberTools 4.2.0**.

For the latest source code, release information and future development, visit the [[GitHub repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools).