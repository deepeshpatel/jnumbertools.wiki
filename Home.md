<h1><span>JNumberTools</span></h1><p><strong><span>JNumberTools</span></strong><span> is an open-source Java library for combinatorics and number theory. It provides generators and algorithms for permutations, combinations, derangements, subsets, Cartesian products, ranking and unranking, and combinatorial number systems.</span></p><p><span>The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.</span></p><p><span>JNumberTools is designed to work with large combinatorial spaces using iterator- and stream-based generation, lexicographical traversal, ranking, unranking and sampling.</span></p><p><strong><span>Current release: 5.0.0</span></strong><span> — released November 28, 2026.</span></p><ul><li><p><a href="https://github.com/deepeshpatel/jnumbertools"><span>GitHub Repository</span></a></p></li><li><p><a href="https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools"><span>Maven Central</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/releases/tag/v5.0.0"><span>Release 5.0.0</span></a></p></li><li><p><a href="https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/5.0.0"><span>Javadocs</span></a></p></li></ul><div><hr></div><h2><span>Installation</span></h2><p><span>Add the following dependency to your project.</span></p><h3><span>Maven</span></h3><pre><code><span>&lt;dependency&gt;
    &lt;groupId&gt;io.github.deepeshpatel&lt;/groupId&gt;
    &lt;artifactId&gt;jnumbertools&lt;/artifactId&gt;
    &lt;version&gt;5.0.0&lt;/version&gt;
&lt;/dependency&gt;</span></code></pre><h3><span>Gradle</span></h3><pre><code><span>implementation 'io.github.deepeshpatel:jnumbertools:5.0.0'</span></code></pre><h3><span>SBT</span></h3><pre><code><span>libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "5.0.0"</span></code></pre><div><hr></div><h2><span>Public API</span></h2><p><span>Version 5.0.0 introduces dedicated static entry points for creating combinatorial generators and performing ranking and unranking operations.</span></p>
Entry point | Purpose
-- | --
Permutation | Unique, k-, repetitive and multiset permutations
Combination | Unique, repetitive and multiset combinations
Subset | All subsets or subsets within a size range
Derangement | Fixed-point-free permutations
Product | Simple, constrained and conditional Cartesian products
Rank | Ranking combinatorial objects
Unrank | Unranking combinatorial objects

<p><span>Subsequent dimensions are added using the corresponding </span><code><span>andDistinct</span></code><span>, </span><code><span>andMultiSelect</span></code><span> and </span><code><span>andInRange</span></code><span> methods.</span></p><pre><code><span>var pizzaBases = List.of("Small", "Medium", "Large");
var cheeses = List.of("Ricotta", "Mozzarella", "Cheddar");
var sauces = List.of("Tomato", "White", "Green");
var toppings = List.of("Tomato", "Capsicum", "Onion", "Corn", "Mushroom");

Product.constrained()
    .ofDistinct(1, pizzaBases)
    .andDistinct(2, cheeses)
    .andMultiSelect(2, sauces)
    .andInRange(1, 5, toppings)
    .lexOrder()
    .forEach(System.out::println);</span></code></pre><h3><span>3. Conditional Product</span></h3><p><span>Use </span><code><span>Product.conditional(...)</span></code><span> when the validity of a tuple depends on conditions between dimensions.</span></p><p><span>The conditional product supports two approaches to expressing constraints:</span></p><ul><li><p><strong><span>Pairwise rules</span></strong><span> — conditions between two dimensions.</span></p></li><li><p><strong><span>Lambda Engine</span></strong><span> — predicates involving multiple dimensions.</span></p></li></ul><h4><span>Pairwise rules</span></h4><pre><code><span>var operatingSystems = List.of("Linux", "Windows", "macOS");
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
    .forEach(System.out::println);</span></code></pre><p><span>Typed whole-product predicate overloads are available for one through five dimensions. The array-based predicate form supports products with more dimensions.</span></p><p><span>Scoped predicates can also be declared with </span><code><span>.when(dimensions...).matches(predicate)</span></code><span> when a predicate depends only on selected dimensions.</span></p><p><span>Lambda predicates are compiled into constraints rather than being repeatedly evaluated during tuple generation, counting or emptiness checks.</span></p><h4><span>Compilation limits</span></h4><p><span>The Lambda Engine has a </span><strong><span>1,000,000 predicate-probe limit</span></strong><span>.</span></p><p><span>For a Lambda rule, the number of probes is determined by:</span></p><p><code><span>antecedent combinations × target values</span></code></p><p><span>The limit applies to predicates over multiple dimensions, including scoped predicates. Unary predicates on a one-dimension product filter input values directly and are not subject to this limit.</span></p><p><span>The conditional-product implementation also applies separate safeguards to multi-dimension loop-block enumeration and combined pair-table construction. These limits address different sources of computational and memory cost.</span></p><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md"><span>Cartesian Product Generators documentation</span></a><span> for the complete API, supported operations, implementation limits and examples.</span></p><div><hr></div><h2><span>Ranking and Unranking</span></h2><p><span>The </span><code><span>Rank</span></code><span> and </span><code><span>Unrank</span></code><span> entry points provide ranking and unranking operations for supported combinatorial objects.</span></p><h3><span>Ranking</span></h3><p><span>The permutation rank builder supports:</span></p><ul><li><p><span>Unique permutations</span></p></li><li><p><span>k-permutations</span></p></li><li><p><span>Repetitive permutations</span></p></li><li><p><span>Multiset permutations</span></p></li><li><p><span>Derangements</span></p></li></ul><p><span>The combination rank builder supports:</span></p><ul><li><p><span>Unique combinations</span></p></li><li><p><span>Repetitive combinations</span></p></li><li><p><span>Multiset combinations</span></p></li></ul><p><span>Example:</span></p><pre><code><span>BigInteger rank = Rank.permutation()
    .unique(3, 2, 1, 0);

BigInteger combinationRank = Rank.combination()
    .unique(8, 1, 2, 3, 4);</span></code></pre><h3><span>Unranking</span></h3><p><span>Unranking reconstructs the combinatorial object at a specified zero-based </span><code><span>BigInteger</span></code><span> rank.</span></p><pre><code><span>int[] permutation = Unrank.permutation()
    .unique(BigInteger.valueOf(5), 3);

int[] kPermutation = Unrank.permutation()
    .k(BigInteger.valueOf(5), 8, 3);

int[] derangement = Unrank.permutation()
    .derangement(BigInteger.valueOf(2), 4);

int[] combination = Unrank.combination()
    .unique(BigInteger.valueOf(9), 5, 3);</span></code></pre><p><span>The available operations depend on the ranking or unranking builder. See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md"><span>Ranking and Unranking documentation</span></a><span> for supported types and validation requirements.</span></p><div><hr></div><h2><span>Number Systems</span></h2><p><span>JNumberTools provides combinatorial number-system representations and algorithms.</span></p><p><span>Version 5.0.0 constructs these representations directly through their respective APIs:</span></p><ul><li><p><code><span>Factoradic.of(...)</span></code></p></li><li><p><code><span>Permutadic.of(...)</span></code></p></li><li><p><code><span>Combinadic.of(..., calculator)</span></code></p></li><li><p><code><span>new Derangadic(order, rank, calculator)</span></code></p></li></ul><p><span>These representations support algorithms associated with permutations, k-permutations, combinations and derangements.</span></p><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md"><span>Number System Algorithms documentation</span></a><span> for details.</span></p><div><hr></div><h2><span>Mathematical Calculator</span></h2><p><span>The reusable </span><code><span>Calculator</span></code><span> provides mathematical and combinatorial calculations used by the library, including factorials, binomial coefficients, permutations, derangements and other combinatorial values.</span></p><p><span>A shared calculator can be supplied to operations when repeated calculations should reuse cached values.</span></p><pre><code><span>import io.github.deepeshpatel.jnumbertools.datastructure.Calculator;

Calculator calculator = new Calculator();</span></code></pre><p><span>See the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md"><span>Mathematical Calculator documentation</span></a><span>.</span></p><div><hr></div><h2><span>Detailed Documentation</span></h2><p><span>The following documentation is maintained in the main repository and corresponds to the </span><strong><span>5.0.0</span></strong><span> release.</span></p><ol start="1"><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/permutations/README.md"><span>Permutation Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/derangements/README.md"><span>Derangement Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/combinations/README.md"><span>Combination Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/sets/README.md"><span>Set and Subset Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md"><span>Cartesian Product Generators</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md"><span>Ranking and Unranking</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md"><span>Number System Algorithms</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md"><span>Mathematical Calculator</span></a></p></li></ol><p><span>Additional documentation:</span></p><ul><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/ValidationRules.md"><span>Validation Rules</span></a></p></li><li><p><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md"><span>Changelog</span></a></p></li></ul><div><hr></div><h2><span>What's New in 5.0.0</span></h2><p><span>Version 5.0.0 introduces a reorganized public API with dedicated static entry points for generator creation, ranking and unranking.</span></p><h3><span>1. Dedicated static API entry points</span></h3><p><span>The new entry points are:</span></p><ul><li><p><code><span>Permutation</span></code></p></li><li><p><code><span>Combination</span></code></p></li><li><p><code><span>Subset</span></code></p></li><li><p><code><span>Derangement</span></code></p></li><li><p><code><span>Product</span></code></p></li><li><p><code><span>Rank</span></code></p></li><li><p><code><span>Unrank</span></code></p></li></ul><p><span>These replace the previous central </span><code><span>JNumberTools</span></code><span>, </span><code><span>RankOf</span></code><span>, and </span><code><span>UnrankOf</span></code><span> facades.</span></p><h3><span>2. Reorganized packages</span></h3><p><span>The public API is now organized into dedicated packages:</span></p><ul><li><p><code><span>entrypoint</span></code><span> for static entry points</span></p></li><li><p><code><span>builders</span></code><span> for generator builders</span></p></li><li><p><code><span>datastructure</span></code><span> for the calculator and supporting data structures</span></p></li></ul><h3><span>3. Simplified Cartesian Product API</span></h3><p><span>Product creation now starts with one of the following:</span></p><ul><li><p><code><span>Product.simple(...)</span></code></p></li><li><p><code><span>Product.constrained()</span></code></p></li><li><p><code><span>Product.conditional(...)</span></code></p></li></ul><p><span>Simple and conditional products receive their dimensions as lists directly, rather than using the previous </span><code><span>cartesianProduct().and(...)</span></code><span> chaining approach.</span></p><h3><span>4. Conditional Product improvements</span></h3><p><span>Natural-order comparison methods are available for conditional-product rule conditions and consequences:</span></p><ul><li><p><code><span>isGreaterThan(...)</span></code></p></li><li><p><code><span>isGreaterThanOrEqual(...)</span></code></p></li><li><p><code><span>isLessThan(...)</span></code></p></li><li><p><code><span>isLessThanOrEqual(...)</span></code></p></li></ul><p><span>These comparisons use </span><code><span>Comparable.compareTo</span></code><span> and are compiled into positional bit sets.</span></p><p><span>The Lambda Engine also supports typed predicates for one through five dimensions, scoped predicates and an array-based predicate form for larger dimension counts.</span></p><p><span>Unary predicates on a one-dimension product filter input values directly and are not subject to the 1,000,000 multi-dimension predicate-probe limit.</span></p><h3><span>5. Direct number-system construction</span></h3><p><span>Number-system representations are now constructed directly using their own APIs:</span></p><ul><li><p><code><span>Factoradic.of(...)</span></code></p></li><li><p><code><span>Permutadic.of(...)</span></code></p></li><li><p><code><span>Combinadic.of(..., calculator)</span></code></p></li><li><p><code><span>new Derangadic(order, rank, calculator)</span></code></p></li></ul><h3><span>Migration note</span></h3><p><span>Version 5.0.0 contains breaking API changes. Code written against earlier versions may need migration.</span></p><p><span>The public Compound Product builder and public </span><code><span>Condition</span></code><span> DSL have been removed. Use the compiled pairwise Conditional Product for pairwise rules and the Lambda Conditional Product for joint predicates, including nested Boolean logic.</span></p><p><span>Refer to the </span><a href="https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md"><span>5.0.0 Changelog</span></a><span> for the complete list of changes.</span></p><div><hr></div><h2><span>Version</span></h2><p><span>This Wiki page describes </span><strong><span>JNumberTools 5.0.0</span></strong><span>.</span></p><p><span>For the latest source code, release information and future development, visit the </span><a href="https://github.com/deepeshpatel/jnumbertools"><span>GitHub repository</span></a><span>.</span></p># JNumberTools

**JNumberTools** is an open-source Java library for combinatorics and number theory. It provides generators and algorithms for permutations, combinations, derangements, subsets, Cartesian products, ranking and unranking, and combinatorial number systems.

The library supports both conventional enumeration and direct access to elements at specific positions in combinatorial sequences. Its builder-based APIs separate the definition of a combinatorial problem from the way its results are consumed.

JNumberTools is designed to work with large combinatorial spaces using iterator- and stream-based generation, lexicographical traversal, ranking, unranking and sampling.

**Current release: 5.0.0** — released November 28, 2026.

- [[GitHub Repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools)
- [[Maven Central](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)
- [[Release 5.0.0](https://github.com/deepeshpatel/jnumbertools/releases/tag/v5.0.0)](https://github.com/deepeshpatel/jnumbertools/releases/tag/v5.0.0)
- [[Javadocs](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/5.0.0)](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/5.0.0)

---

## Installation

Add the following dependency to your project.

### Maven

```xml
<dependency>
    <groupId>io.github.deepeshpatel</groupId>
    <artifactId>jnumbertools</artifactId>
    <version>5.0.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.deepeshpatel:jnumbertools:5.0.0'
```

### SBT

```sbt
libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "5.0.0"
```

---

## Public API

Version 5.0.0 introduces dedicated static entry points for creating combinatorial generators and performing ranking and unranking operations.

| Entry point | Purpose |
|---|---|
| `Permutation` | Unique, k-, repetitive and multiset permutations |
| `Combination` | Unique, repetitive and multiset combinations |
| `Subset` | All subsets or subsets within a size range |
| `Derangement` | Fixed-point-free permutations |
| `Product` | Simple, constrained and conditional Cartesian products |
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

### 5. Ranking and Unranking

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
| `Product.conditional(...)` | Generates tuples subject to compiled conditions |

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

The simple-product builder also supports operations such as `lexOrderMth(...)`, `byRanks(...)`, `choice(...)`, `sample(...)`, `count()` and `isEmpty()`.

### 2. Constrained Product

Use `Product.constrained()` when dimensions are themselves combinations, multi-selections or subsets within a size range.

| Method | Meaning |
|---|---|
| `ofDistinct(quantity, elements)` | Fixed-size combinations without repetition |
| `ofMultiSelect(quantity, elements)` | Fixed-size combinations with repetition |
| `ofInRange(from, to, elements)` | Subsets whose sizes are in the inclusive range |

Subsequent dimensions are added using the corresponding `andDistinct`, `andMultiSelect` and `andInRange` methods.

```java
var pizzaBases = List.of("Small", "Medium", "Large");
var cheeses = List.of("Ricotta", "Mozzarella", "Cheddar");
var sauces = List.of("Tomato", "White", "Green");
var toppings = List.of("Tomato", "Capsicum", "Onion", "Corn", "Mushroom");

Product.constrained()
    .ofDistinct(1, pizzaBases)
    .andDistinct(2, cheeses)
    .andMultiSelect(2, sauces)
    .andInRange(1, 5, toppings)
    .lexOrder()
    .forEach(System.out::println);
```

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

Lambda predicates are compiled into constraints rather than being repeatedly evaluated during tuple generation, counting or emptiness checks.

#### Compilation limits

The Lambda Engine has a **1,000,000 predicate-probe limit**.

For a Lambda rule, the number of probes is determined by:

`antecedent combinations × target values`

The limit applies to predicates over multiple dimensions, including scoped predicates. Unary predicates on a one-dimension product filter input values directly and are not subject to this limit.

The conditional-product implementation also applies separate safeguards to multi-dimension loop-block enumeration and combined pair-table construction. These limits address different sources of computational and memory cost.

See the [[Cartesian Product Generators documentation](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md) for the complete API, supported operations, implementation limits and examples.

---

## Ranking and Unranking

The `Rank` and `Unrank` entry points provide ranking and unranking operations for supported combinatorial objects.

### Ranking

The permutation rank builder supports:

- Unique permutations
- k-permutations
- Repetitive permutations
- Multiset permutations
- Derangements

The combination rank builder supports:

- Unique combinations
- Repetitive combinations
- Multiset combinations

Example:

```java
BigInteger rank = Rank.permutation()
    .unique(3, 2, 1, 0);

BigInteger combinationRank = Rank.combination()
    .unique(8, 1, 2, 3, 4);
```

### Unranking

Unranking reconstructs the combinatorial object at a specified zero-based `BigInteger` rank.

```java
int[] permutation = Unrank.permutation()
    .unique(BigInteger.valueOf(5), 3);

int[] kPermutation = Unrank.permutation()
    .k(BigInteger.valueOf(5), 8, 3);

int[] derangement = Unrank.permutation()
    .derangement(BigInteger.valueOf(2), 4);

int[] combination = Unrank.combination()
    .unique(BigInteger.valueOf(9), 5, 3);
```

The available operations depend on the ranking or unranking builder. See the [[Ranking and Unranking documentation](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md) for supported types and validation requirements.

---

## Number Systems

JNumberTools provides combinatorial number-system representations and algorithms.

Version 5.0.0 constructs these representations directly through their respective APIs:

- `Factoradic.of(...)`
- `Permutadic.of(...)`
- `Combinadic.of(..., calculator)`
- `new Derangadic(order, rank, calculator)`

These representations support algorithms associated with permutations, k-permutations, combinations and derangements.

See the [[Number System Algorithms documentation](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md) for details.

---

## Mathematical Calculator

The reusable `Calculator` provides mathematical and combinatorial calculations used by the library, including factorials, binomial coefficients, permutations, derangements and other combinatorial values.

A shared calculator can be supplied to operations when repeated calculations should reuse cached values.

```java
import io.github.deepeshpatel.jnumbertools.datastructure.Calculator;

Calculator calculator = new Calculator();
```

See the [[Mathematical Calculator documentation](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md).

---

## Detailed Documentation

The following documentation is maintained in the main repository and corresponds to the **5.0.0** release.

1. [[Permutation Generators](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/permutations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/permutations/README.md)
2. [[Derangement Generators](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/derangements/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/derangements/README.md)
3. [[Combination Generators](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/combinations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/combinations/README.md)
4. [[Set and Subset Generators](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/sets/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/sets/README.md)
5. [[Cartesian Product Generators](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/products/README.md)
6. [[Ranking and Unranking](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/ranking/README.md)
7. [[Number System Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/numbersystem/README.md)
8. [[Mathematical Calculator](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/docs/calculator/README.md)

Additional documentation:

- [[Validation Rules](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/ValidationRules.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/ValidationRules.md)
- [[Changelog](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md)

---

## What's New in 5.0.0

Version 5.0.0 introduces a reorganized public API with dedicated static entry points for generator creation, ranking and unranking.

### 1. Dedicated static API entry points

The new entry points are:

- `Permutation`
- `Combination`
- `Subset`
- `Derangement`
- `Product`
- `Rank`
- `Unrank`

These replace the previous central `JNumberTools`, `RankOf`, and `UnrankOf` facades.

### 2. Reorganized packages

The public API is now organized into dedicated packages:

- `entrypoint` for static entry points
- `builders` for generator builders
- `datastructure` for the calculator and supporting data structures

### 3. Simplified Cartesian Product API

Product creation now starts with one of the following:

- `Product.simple(...)`
- `Product.constrained()`
- `Product.conditional(...)`

Simple and conditional products receive their dimensions as lists directly, rather than using the previous `cartesianProduct().and(...)` chaining approach.

### 4. Conditional Product improvements

Natural-order comparison methods are available for conditional-product rule conditions and consequences:

- `isGreaterThan(...)`
- `isGreaterThanOrEqual(...)`
- `isLessThan(...)`
- `isLessThanOrEqual(...)`

These comparisons use `Comparable.compareTo` and are compiled into positional bit sets.

The Lambda Engine also supports typed predicates for one through five dimensions, scoped predicates and an array-based predicate form for larger dimension counts.

Unary predicates on a one-dimension product filter input values directly and are not subject to the 1,000,000 multi-dimension predicate-probe limit.

### 5. Direct number-system construction

Number-system representations are now constructed directly using their own APIs:

- `Factoradic.of(...)`
- `Permutadic.of(...)`
- `Combinadic.of(..., calculator)`
- `new Derangadic(order, rank, calculator)`

### Migration note

Version 5.0.0 contains breaking API changes. Code written against earlier versions may need migration.

The public Compound Product builder and public `Condition` DSL have been removed. Use the compiled pairwise Conditional Product for pairwise rules and the Lambda Conditional Product for joint predicates, including nested Boolean logic.

Refer to the [[5.0.0 Changelog](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md)](https://github.com/deepeshpatel/jnumbertools/blob/v5.0.0/CHANGELOG.md) for the complete list of changes.

---

## Version

This Wiki page describes **JNumberTools 5.0.0**.

For the latest source code, release information and future development, visit the [[GitHub repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools).