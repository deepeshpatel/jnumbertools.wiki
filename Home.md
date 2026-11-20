# JNumberTools

**JNumberTools** is an open-source Java library for combinatorics and number theory. It provides permutations, combinations, Cartesian products, derangements, and ranking/unranking algorithms, including constrained generation and lexicographical sampling.

The library is designed to support both conventional enumeration and direct access to elements at specific positions in a combinatorial sequence.

**Current release: 4.1.0**

- [[GitHub Repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools)
- [[Maven Central](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)
- [[Release 4.1.0](https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.1.0)](https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.1.0)
- [[Javadocs](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.1.0)](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.1.0)

---

## Installation

Add the following dependency to your `pom.xml`:

### Maven

```xml
<dependency>
    <groupId>io.github.deepeshpatel</groupId>
    <artifactId>jnumbertools</artifactId>
    <version>4.1.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.deepeshpatel:jnumbertools:4.1.0'
```

### SBT

```sbt
libraryDependencies += "io.github.deepeshpatel" % "jnumbertools" % "4.1.0"
```

---

## Quick Example

Every generator (permutations, derangements, combinations, subsets and Cartesian products) is obtained from a builder, and every builder offers the same core operations: `lexOrder()`, `lexOrderMth(m, start)`, `byRanks(ranks)`, `choice(n, random)`, `sample(n, random)`, `count()` and `isEmpty()`.

**Conventional enumeration** — generate every result in lexicographic order:

```java
var combinations = JNumberTools.combinations().unique(5, 3);
combinations.lexOrder().forEach(System.out::println);
combinations.count();   // 10
```

**Direct access by rank** — the second example accesses the requested ranks directly rather than generating and skipping every result before it, which matters once the number of results grows astronomically large:

```java
var permutations = JNumberTools.permutationsOf("A", "B", "C", "D", "E");
permutations.byRanks(List.of(BigInteger.ZERO, BigInteger.valueOf(50), BigInteger.valueOf(119)))
        .forEach(System.out::println);
```

---

## Detailed Documentation

The following documentation is maintained in the main repository and corresponds to the 4.1.0 release.

1. [[Permutation Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/permutations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/permutations/README.md)
2. [[Derangement Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/derangements/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/derangements/README.md)
3. [[Combination Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/combinations/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/combinations/README.md)
4. [[Set and Subset Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/sets/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/sets/README.md)
5. [[Cartesian Product Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/products/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/products/README.md)
6. [[Ranking Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/ranking/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/ranking/README.md)
7. [[Number System Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/numbersystem/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/numbersystem/README.md)
8. [[Mathematical Calculator](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/calculator/README.md)](https://github.com/deepeshpatel/jnumbertools/blob/v4.1.0/docs/calculator/README.md)

New in 4.1.0: the Cartesian Product doc (#5) now also covers the conditional product — `conditionalProductOf(list)`, rules with `when(...).is(...).then(...).isOneOf(...)`, `anyOrder()`, and the `LexOrderStrategy` options (`PRUNED_BITSET`, `PRUNED_DFS`, `DP`, `ADAPTIVE`).

---

The library also separates the construction of a combinatorial problem from the consumption of its results: a builder describes *what* to generate (and, for Cartesian products, which combinations are valid), while `lexOrder()`, `byRanks(...)`, `choice(...)` and `sample(...)` describe *how* to consume it, without materializing the full result set.

## Version

This Wiki page describes **JNumberTools 4.1.0**.

For the latest source code, release information, and future development, visit the [[GitHub repository](https://github.com/deepeshpatel/jnumbertools)](https://github.com/deepeshpatel/jnumbertools).
</content>