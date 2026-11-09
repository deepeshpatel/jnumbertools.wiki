# JNumberTools

**JNumberTools** is an open-source Java library for combinatorics and number theory. It provides generators, ranking and unranking algorithms, combinatorial number systems, and mathematical functions for working with large combinatorial spaces.

The library is designed to support both conventional enumeration and direct access to elements at specific positions in a combinatorial sequence.

**Current release: 4.0.0**

- [GitHub Repository](https://github.com/deepeshpatel/jnumbertools)
- [Maven Central](https://central.sonatype.com/artifact/io.github.deepeshpatel/jnumbertools)
- [Release 4.0.0](https://github.com/deepeshpatel/jnumbertools/releases/tag/v4.0.0)
- [Javadocs](https://javadoc.io/doc/io.github.deepeshpatel/jnumbertools/4.0.0)

---

## Installation

### Maven

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.deepeshpatel</groupId>
    <artifactId>jnumbertools</artifactId>
    <version>4.0.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.deepeshpatel:jnumbertools:4.0.0'
```

---

## Features

JNumberTools provides the following capabilities.

| Area | Capabilities |
|---|---|
| Permutations | Unique, k-permutations, repetitive and multiset permutations |
| Derangements | Lexicographical derangement generation |
| Combinations | Unique, repetitive and multiset combinations |
| Sets and subsets | All subsets and subsets within a specified size range |
| Cartesian products | Simple and constrained Cartesian products |
| Ranking and unranking | Direct conversion between supported combinatorial objects and their lexicographical ranks |
| Number systems | Factoradic, Permutadic, Combinadic and Derangadic |
| Mathematical calculator | Factorials, binomial coefficients, permutations, subfactorials, multinomial coefficients and related functions |

Generators provide several ways to access their results, including:

- **Lexicographical generation:** Enumerate results in lexicographical order.
- **Every-Mth generation:** Generate results at regular rank intervals without sequentially traversing all preceding results.
- **Rank-based generation:** Request results at explicitly supplied ranks.
- **Random choice:** Generate random results with replacement.
- **Random sample:** Generate random results without replacement.

Counts are represented using `BigInteger`, allowing combinatorial spaces much larger than the range of primitive integer types.

---

## Quick Example

Generate all unique permutations of three elements:

```java
import io.github.deepeshpatel.jnumbertools.JNumberTools;

public class Example {
    public static void main(String[] args) {
        JNumberTools.permutations()
            .unique("A", "B", "C")
            .lexOrder()
            .stream()
            .forEach(System.out::println);
    }
}
```

Generate every 100th unique permutation, starting from rank 0:

```java
JNumberTools.permutations()
    .unique(100)
    .lexOrderMth(100, 0)
    .stream()
    .forEach(System.out::println);
```

The second example accesses the requested ranks directly rather than generating and discarding the preceding permutations.

---

## Detailed Documentation

The following documentation is maintained in the main repository and corresponds to the 4.0.0 release.

1. [Permutation Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/permutations/README.md)
2. [Derangement Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/derangements/README.md)
3. [Combination Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/combinations/README.md)
4. [Set and Subset Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/sets/README.md)
5. [Cartesian Product Generators](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/products/README.md)
6. [Ranking Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/ranking/README.md)
7. [Number System Algorithms](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/numbersystem/README.md)
8. [Mathematical Calculator](https://github.com/deepeshpatel/jnumbertools/blob/v4.0.0/docs/calculator/README.md)

---

## Design Philosophy

JNumberTools focuses on making combinatorial generation practical even when the number of possible results is extremely large.

Instead of requiring applications to enumerate every preceding result, supported generators provide direct access through rank-based operations. This makes it possible to work with specific regions of very large combinatorial spaces.

The library also separates the construction of a combinatorial problem from the generation strategy through builder-based APIs.

---

## Version

This Wiki page describes **JNumberTools 4.0.0**.

For the latest source code, release information, and future development, visit the [GitHub repository](https://github.com/deepeshpatel/jnumbertools).