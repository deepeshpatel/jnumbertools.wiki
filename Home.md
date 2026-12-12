<h1><span>JNumberTools</span></h1><p><strong><span>JNumberTools</span></strong><span> is an open-source Java library for combinatorics and number theory. It provides generators and algorithms for permutations, combinations, derangements, subsets, Cartesian products, integer partitions, ranking and unranking, and combinatorial number systems.</span></p><p><span>The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.</span></p><p><span>JNumberTools is designed to work with large combinatorial spaces using iterator- and stream-based generation, lexicographical traversal, ranking, unranking and sampling.</span></p><p><strong><span>Current release: 6.0.0</span></strong><span> — released December 12, 2026.</span></p><ul><li><p><a href="https://github.com/deepeshpatel/jnumbertools"><span>GitHub Repository</span></a></p></li><li><p><a href="https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools"><span>Maven Central</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/releases/tag/v6.0.0"><span>Release 6.0.0</span></a></p></li><li><p><a href="https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/6.0.0"><span>Javadocs</span></a></p></li></ul><div><hr></div><h2><span>Installation</span></h2><p><span>JNumberTools requires </span><strong><span>Java 17 or later</span></strong><span> and has zero runtime dependencies.</span></p><p><span>Add the following dependency to your project.</span></p><h3><span>Maven</span></h3><pre><code><span>&lt;dependency&gt;
    &lt;groupId&gt;io.github.deepeshpatel&lt;/groupId&gt;
    &lt;artifactId&gt;jnumbertools&lt;/artifactId&gt;
    &lt;version&gt;6.0.0&lt;/version&gt;
&lt;/dependency&gt;</span></code></pre><h3><span>Gradle</span></h3><pre><code><span>implementation 'io.github.deepeshpatel:jnumbertools:6.0.0'</span></code></pre><h3><span>SBT</span></h3><pre><code><span>libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "6.0.0"</span></code></pre><div><hr></div><h2><span>Public API</span></h2><p><span>The public API provides dedicated static entry points for creating combinatorial generators and performing ranking and unranking operations.</span></p>
Entry point | Purpose
-- | --
Permutation | Unique, k-, repetitive and multiset permutations
Combination | Unique, repetitive and multiset combinations
Subset | All subsets or subsets within a size range
Derangement | Fixed-point-free permutations
Product | Simple, constrained and conditional Cartesian products
Partition | Integer partition generation, counting and ranking
Rank | Ranking combinatorial objects
Unrank | Unranking combinatorial objects

<h3><span>1. Simple Product</span></h3><p><span>Pass one list for each dimension. The lists are supplied in tuple order.</span></p><pre><code><span>var sizes = List.of("Small", "Medium", "Large");
var crusts = List.of("Flatbread", "Neapolitan", "Thin Crust");
var cheeses = List.of("Ricotta", "Mozzarella", "Cheddar");

Product.simple(sizes, crusts, cheeses)
    .lexOrder()
    .forEach(System.out::println);</span></code></pre><p><span>The simple-product builder supports operations such as </span><code><span>lexOrderMth(...)</span></code><span>, </span><code><span>byRanks(...)</span></code><span>, </span><code><span>choice(...)</span></code><span>, </span><code><span>sample(...)</span></code><span>, </span><code><span>count()</span></code><span> and </span><code><span>isEmpty()</span></code><span>.</span></p><p><span>Fixed-arity typed overloads are available for one through five dimensions. These return typed tuple results (</span><code><span>Tuple2</span></code><span> through </span><code><span>Tuple5</span></code><span> where applicable). For callers who need the underlying list-based representation, typed Simple builders provide </span><code><span>toUntyped()</span></code><span>. The untyped varargs overload remains available for arbitrary dimension counts.</span></p><h3><span>2. Constrained Product</span></h3><p><span>Use </span><code><span>Product.constrained()</span></code><span> when dimensions are themselves combinations, multi-selections or subsets within a size range.</span></p><p><span>The constrained-product API supports:</span></p><ul><li><p><code><span>distinct</span></code><span> — selections without repetition.</span></p></li><li><p><code><span>multiSelect</span></code><span> — selections with repetition.</span></p></li><li><p><code><span>inRange</span></code><span> — subset selections within an inclusive size range.</span></p></li></ul><p><span>The dimensions are defined through the constrained-product factory API. Fixed-arity typed builders preserve dimension boundaries for one through five dimensions. Each tuple component represents the selected list for that dimension.</span></p><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md"><span>Cartesian Product Generators documentation</span></a><span> for the current factory signatures and examples.</span></p><h3><span>3. Conditional Product</span></h3><p><span>Use </span><code><span>Product.conditional(...)</span></code><span> when the validity of a tuple depends on conditions between dimensions.</span></p><p><span>The conditional product supports two approaches to expressing constraints:</span></p><ul><li><p><strong><span>Pairwise rules</span></strong><span> — conditions between two dimensions.</span></p></li><li><p><strong><span>Lambda Engine</span></strong><span> — predicates involving multiple dimensions.</span></p></li></ul><h4><span>Pairwise rules</span></h4><pre><code><span>var operatingSystems = List.of("Linux", "Windows", "macOS");
var browsers = List.of("Firefox", "Safari", "Chrome");
var networks = List.of("4G", "WiFi", "Ethernet");

Product.conditional(operatingSystems, browsers, networks)
    .when(operatingSystems).is("Linux")
    .then(browsers).isOneOf("Firefox", "Safari")
    .lexOrder()
    .forEach(System.out::println);</span></code></pre><p><span>Pairwise rules support exact counting, lexicographical traversal, every-M-th traversal, direct rank access, random choice and sampling over valid tuples.</span></p><p><span>The conditions are compiled into constraints. Invalid branches can be pruned without generating and filtering the complete Cartesian product.</span></p><h4><span>Lambda Engine</span></h4><p><span>Use the Lambda Engine when a condition involves multiple dimensions and is more naturally expressed as a Java predicate.</span></p><pre><code><span>Product.conditional(operatingSystems, browsers, networks)
    .withLambda(operatingSystems, browsers, networks)
    .when((os, browser, network) -&gt;
        !os.equals("Linux")
            || browser.equals("Firefox")
            || browser.equals("Safari"))
    .lexOrder()
    .forEach(System.out::println);</span></code></pre><p><span>Typed whole-product predicate overloads are available for one through five dimensions. The array-based predicate form supports products with more dimensions.</span></p><p><span>Scoped predicates can also be declared with </span><code><span>.when(dimensions...).matches(predicate)</span></code><span> when a predicate depends only on selected dimensions.</span></p><h4><span>Compilation limits and interpreted fallback</span></h4><p><span>The Lambda Engine has a </span><strong><span>1,000,000 predicate-probe limit</span></strong><span> for compiling multi-dimensional predicates.</span></p><p><span>For a Lambda rule, the number of probes is determined by:</span></p><p><code><span>antecedent combinations × target values</span></code></p><p><span>The limit applies to predicates over multiple dimensions, including scoped predicates. Unary predicates on a one-dimension product filter input values directly and are not subject to this limit.</span></p><p><span>When a predicate exceeds the compilation limit, the default behavior is to use an interpreted fallback. This allows traversal and </span><code><span>isEmpty()</span></code><span> operations to remain available without compiling the predicate into constraints.</span></p><p><span>The interpreted fallback does not support exact counting, rank-based operations, random choice or sampling. Applications that prefer fail-fast behavior can configure </span><code><span>ProbeLimitFallback.THROW</span></code><span>.</span></p><p><span>The conditional-product implementation also applies separate safeguards to multi-dimension loop-block enumeration and combined pair-table construction. These limits address different sources of computational and memory cost.</span></p><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md"><span>Cartesian Product Generators documentation</span></a><span> for the complete API, supported operations, implementation limits and examples.</span></p><div><hr></div><h2><span>Integer Partitions</span></h2><p><span>The </span><code><span>Partition</span></code><span> entry point provides integer partition generation and operations over ordered partition sequences.</span></p><p><span>An integer partition of a positive integer is a representation of that integer as a sum of positive integers, where the order of the summands is ignored.</span></p><p></p># JNumberTools

**JNumberTools** is an open-source Java library for combinatorics and number theory. It provides generators and algorithms for permutations, combinations, derangements, subsets, Cartesian products, integer partitions, ranking and unranking, and combinatorial number systems.

The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.

JNumberTools is designed to work with large combinatorial spaces using iterator- and stream-based generation, lexicographical traversal, ranking, unranking and sampling.

**Current release: 6.0.0** — released December 12, 2026.

- [[GitHub Repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools)
- [[Maven Central](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)
- [[Release 6.0.0](https://github.com/deepeshpatel/jnumbertools/releases/tag/v6.0.0)](https://github.com/deepeshpatel/jnumbertools/releases/tag/v6.0.0)
- [[Javadocs](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/6.0.0)](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/6.0.0)

---

## Installation

JNumberTools requires **Java 17 or later** and has zero runtime dependencies.

Add the following dependency to your project.

### Maven

```xml
<dependency>
    <groupId>io.github.deepeshpatel</groupId>
    <artifactId>jnumbertools</artifactId>
    <version>6.0.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.deepeshpatel:jnumbertools:6.0.0'
```

### SBT

```sbt
libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "6.0.0"
```

---

## Public API

The public API provides dedicated static entry points for creating combinatorial generators and performing ranking and unranking operations.

| Entry point | Purpose |
|---|---|
| `Permutation` | Unique, k-, repetitive and multiset permutations |
| `Combination` | Unique, repetitive and multiset combinations |
| `Subset` | All subsets or subsets within a size range |
| `Derangement` | Fixed-point-free permutations |
| `Product` | Simple, constrained and conditional Cartesian products |
| `Partition` | Integer partition generation, counting and ranking |
| `Rank` | Ranking combinatorial objects |
| `Unrank` | Unranking combinatorial objects |

The public API is organized into the following packages:

- `io.github.deepeshpatel.jnumbertools.entrypoint` — static API entry points
- `io.github.deepeshpatel.jnumbertools.builders` — generator builders
- `io.github.deepeshpatel.jnumbertools.datastructure` — reusable mathematical calculator and supporting data structures

The `Calculator` can be shared between operations when reusing combinatorial calculation caches is desirable.

---

## Quick Examples

### 1. Permutations

Generate unique permutations in lexicographical order:

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Permutation;

var permutations = Permutation.unique("A", "B", "C");

permutations.lexOrder()
    .forEach(System.out::println);
```

### 2. Combinations

Generate all combinations of three elements selected from five:

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Combination;

var combinations = Combination.unique(3, "A", "B", "C", "D", "E");

combinations.lexOrder()
    .forEach(System.out::println);
```

The total number of combinations is:

```java
combinations.count();  // 10
```

### 3. Subsets

Generate subsets whose sizes range from one to two:

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Subset;

var subsets = Subset.of("A", "B", "C")
    .inRange(1, 2);

subsets.lexOrder()
    .forEach(System.out::println);
```

### 4. Cartesian Product

Generate the Cartesian product of multiple dimensions:

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Product;
import java.util.List;

var products = Product.simple(
    List.of("Linux", "Windows"),
    List.of("Firefox", "Chrome")
);

products.lexOrder()
    .forEach(System.out::println);
```

### 5. Integer Partitions

Generate the integer partitions of a number:

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Partition;

Partition.of(5)
    .generate()
    .forEach(System.out::println);
```

Integer partitions are generated in non-increasing lexicographical order by default.

### 6. Ranking and Unranking

Ranking returns the zero-based lexicographical position of a combinatorial object. Unranking reconstructs the object at a specified rank.

```java
import io.github.deepeshpatel.jnumbertools.entrypoint.Rank;
import io.github.deepeshpatel.jnumbertools.entrypoint.Unrank;
import java.math.BigInteger;

// Rank a unique permutation
BigInteger rank = Rank.permutation()
    .unique(2, 0, 1);

// Retrieve a unique permutation at a given rank
int[] permutation = Unrank.permutation()
    .unique(BigInteger.valueOf(5), 3);
```

Ranks use `BigInteger`, allowing operations on combinatorial spaces whose sizes exceed the range of primitive integer types.

---

## Cartesian Product Generators

The `Product` entry point provides three product builder families.

| API | Purpose |
|---|---|
| `Product.simple(...)` | Generates the full Cartesian product |
| `Product.constrained()` | Uses combinations, multi-selections or subset ranges as dimensions |
| `Product.conditional(...)` | Generates tuples subject to conditions |

### 1. Simple Product

Pass one list for each dimension. The lists are supplied in tuple order.

```java
var sizes = List.of("Small", "Medium", "Large");
var crusts = List.of("Flatbread", "Neapolitan", "Thin Crust");
var cheeses = List.of("Ricotta", "Mozzarella", "Cheddar");

Product.simple(sizes, crusts, cheeses)
    .lexOrder()
    .forEach(System.out::println);
```

The simple-product builder supports operations such as `lexOrderMth(...)`, `byRanks(...)`, `choice(...)`, `sample(...)`, `count()` and `isEmpty()`.

Fixed-arity typed overloads are available for one through five dimensions. These return typed tuple results (`Tuple2` through `Tuple5` where applicable). For callers who need the underlying list-based representation, typed Simple builders provide `toUntyped()`. The untyped varargs overload remains available for arbitrary dimension counts.

### 2. Constrained Product

Use `Product.constrained()` when dimensions are themselves combinations, multi-selections or subsets within a size range.

The constrained-product API supports:

- `distinct` — selections without repetition.
- `multiSelect` — selections with repetition.
- `inRange` — subset selections within an inclusive size range.

The dimensions are defined through the constrained-product factory API. Fixed-arity typed builders preserve dimension boundaries for one through five dimensions. Each tuple component represents the selected list for that dimension.

See the [[Cartesian Product Generators documentation](https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md) for the current factory signatures and examples.

### 3. Conditional Product

Use `Product.conditional(...)` when the validity of a tuple depends on conditions between dimensions.

The conditional product supports two approaches to expressing constraints:

- **Pairwise rules** — conditions between two dimensions.
- **Lambda Engine** — predicates involving multiple dimensions.

#### Pairwise rules

```java
var operatingSystems = List.of("Linux", "Windows", "macOS");
var browsers = List.of("Firefox", "Safari", "Chrome");
var networks = List.of("4G", "WiFi", "Ethernet");

Product.conditional(operatingSystems, browsers, networks)
    .when(operatingSystems).is("Linux")
    .then(browsers).isOneOf("Firefox", "Safari")
    .lexOrder()
    .forEach(System.out::println);
```

Pairwise rules support exact counting, lexicographical traversal, every-M-th traversal, direct rank access, random choice and sampling over valid tuples.

The conditions are compiled into constraints. Invalid branches can be pruned without generating and filtering the complete Cartesian product.

#### Lambda Engine

Use the Lambda Engine when a condition involves multiple dimensions and is more naturally expressed as a Java predicate.

```java
Product.conditional(operatingSystems, browsers, networks)
    .withLambda(operatingSystems, browsers, networks)
    .when((os, browser, network) ->
        !os.equals("Linux")
            || browser.equals("Firefox")
            || browser.equals("Safari"))
    .lexOrder()
    .forEach(System.out::println);
```

Typed whole-product predicate overloads are available for one through five dimensions. The array-based predicate form supports products with more dimensions.

Scoped predicates can also be declared with `.when(dimensions...).matches(predicate)` when a predicate depends only on selected dimensions.

#### Compilation limits and interpreted fallback

The Lambda Engine has a **1,000,000 predicate-probe limit** for compiling multi-dimensional predicates.

For a Lambda rule, the number of probes is determined by:

`antecedent combinations × target values`

The limit applies to predicates over multiple dimensions, including scoped predicates. Unary predicates on a one-dimension product filter input values directly and are not subject to this limit.

When a predicate exceeds the compilation limit, the default behavior is to use an interpreted fallback. This allows traversal and `isEmpty()` operations to remain available without compiling the predicate into constraints.

The interpreted fallback does not support exact counting, rank-based operations, random choice or sampling. Applications that prefer fail-fast behavior can configure `ProbeLimitFallback.THROW`.

The conditional-product implementation also applies separate safeguards to multi-dimension loop-block enumeration and combined pair-table construction. These limits address different sources of computational and memory cost.

See the [[Cartesian Product Generators documentation](https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v6.0.0/docs/products/README.md) for the complete API, supported operations, implementation limits and examples.

---

## Integer Partitions

The `Partition` entry point provides integer partition generation and operations over ordered partition sequences.

An integer partition of a positive integer is a representation of that integer as a sum of positive integers, where the order of the summands is ignored.