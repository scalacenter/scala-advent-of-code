import Solver from "../../../../../website/src/components/Solver.js"

# Day 11: Sprawling Warehouse

by [@merlinorg](https://github.com/merlinorg)

## Puzzle description

https://adventofcode.com/2026/day/11

## Overview of problem

This challenge is asking you to first compute the result of
performing a sequence of conditional arithmetic instructions
on an initial value, and then to compute the possible initial
values that could result in a specific output value.

## Modeling the instructions

The instructions consist of two arithmetic operations,
add and subtract, each with an optional condition that is either
less than or greater than; e.g. $acc ← acc + 1\text{ if }acc < 10$.
We will model this with `enum`.

```scala
enum Instruction:
  case Add(a: Long, condition: Option[Condition])
  case Subtract(a: Long, condition: Option[Condition])

enum Condition:
  case Less(b: Long)
  case Greater(b: Long)
```

## Parsing the instructions

The instructions come as a sequence of explicit statements:

```
acc = acc + 48 if acc < 460
acc = 1538 - acc
```

We will parse this using [string interpolator pattern matching](https://docs.scala-lang.org/scala3/book/string-interpolation.html).

```scala
def parse(input: String): List[Instruction] =
  input.linesIterator.toList.collect:
    case s"acc = acc + ${Long(a)}"                 => Add(a, None)
    case s"acc = acc + ${Long(a)} ${Condition(c)}" => Add(a, Some(c))
    case s"acc = ${Long(a)} - acc"                 => Subtract(a, None)
    case s"acc = ${Long(a)} - acc ${Condition(c)}" => Subtract(a, Some(c))
    case unknown                                   => throw Error(unknown)

object Condition:
  def unapply(s: String): Option[Condition] = PartialFunction.condOpt(s):
    case s"if acc < ${L(b)}" => Less(b)
    case s"if acc > ${L(b)}" => Greater(b)
```

This uses a helper for parsing `Long` values:

```scala
object Long:
  def unapply(string: String): Option[Long] = string.toLongOption
```

## Part 1

Part 1 asks us to compute the result of applying the sequence of instructions
to a specified initial value. In functional programming, this is called
[`foldLeft`](https://www.scala-lang.org/api/current/scala/collection/immutable/List.html#foldLeft-fffff9e1):
We start with an initial value, and combine each element of the list
with that value to produce the next value (the accumulator).

```scala
def part1(input: String): Long =
  parse(input).foldLeft(2026L):
    case (acc, Add(a, cond)) if cond.forall(_(acc))      => acc + a
    case (acc, Subtract(a, cond)) if cond.forall(_(acc)) => a - acc
    case (acc, _)                                        => acc
```

To test whether a condition matches the current accumulator value
we use `forall` which matches if the option is empty or if the
following method on the `Condition` enum passes:

```scala
enum Condition:
  ...
  def apply(acc: Long): Boolean = this match
    case Less(b)    => acc < b
    case Greater(b) => acc > b
```

## Part 2

Part 2 asks us to consider the opposite question: Rather than evaluating
the output for a given input, consider what inputs could produce a given
output (specifically, 2026).

### A naïve approach

At first blush, if you consider the instruction $acc ← acc + 10$, to
compute what input would produce the desired output you can simply invert
the arithmetic. In this case, that means subtracting $10$: $2026 - 10 = 2016$.
So for that instruction, the input that produces $2026$ is simply $2016$.

For the conditional instruction, $acc ← acc + 10\text{ if }acc < 2020$,
instead of just a single input value, there are two inputs that produce
the desired output: One if the condition was met, and one if not:
$2016$, as before, and now also $2026$. The condition does not admit $2026$
so it passes through unchanged.

It is also possible for a conditional instruction to only result in only a single
input value; $acc ← acc + 10\text{ if }acc < 2030$ will only work
for the input $2016$, as $2026$ will become $2036$.

Using this observation, we can compute the possible input values simply by
running the instructions in reverse. At each step, we take all of the possible
input values determined so far, compute all possible input values that could
produce those, and continue up the list:

```
// inputs: 2010, 2011, 2015, 2016
acc = acc + 10
// inputs: 2020, 2021, 2025, 2026
acc = acc + 5  if acc < 2025
// inputs: 2025, 2026
acc = acc + 1  if acc < 2026
// output: 2026
```

The failure of this approach becomes apparent when you look at the puzzle input.
In my case, there are $94$ conditional instructions. That means our space
of inputs is potentially $2^{94}$ values, which is simply computationally
intractable.

### Examining the actual inputs

The solution to this challenge becomes evident when you examine the actual
puzzle inputs. The answer to the sample problem is the
following list of values, 412, 415, 416, 421, 422, 423, 424, 429, 430, 433,
438, 441, 442, 447, 448, 449, ... Looking closely, this contains surprisingly
many sequences of consecutive numbers: 415–416, 421–424, 429–430, 441–442, 447–450.

In fact, running just the final instructions of my actual puzzle input by hand,
it is clear that they are simply computing a single exponentially growing sequence
of consecutive numbers. The sequence does not break until far into the instructions.

This leads to the idea that we should solve this problem not by sending individual
values back through the operations, but rather we should send intervals of numbers
backwards, so we only need to actually process the minimum and maximum of each
interval rather than the vast number of values between.

### Modeling ranges of numbers

There are [interval tree](https://en.wikipedia.org/wiki/Interval_tree) data
structures for modeling collections of ranges of numbers; see also
[DIET](https://web.engr.oregonstate.edu/~erwig/diet/).

For simplicity, we will just use a disjoint (meaning no overlapping) `List` of
[`NumericRange.Inclusive`](https://www.scala-lang.org/api/current/scala/collection/immutable/NumericRange$$Inclusive.html).
These are written as `1 to 10` which is the inclusive range from 1 through 10. Ranges can be degenerate, so `11 to 10` is an empty range.

To work with these ranges we will add a type alias and few useful extensions
to count the number of values in a range and to exclude values above or below
a limit.

```scala
import scala.collection.immutable.NumericRange

type Interval = NumericRange.Inclusive[Long]

extension (self: Interval)
  def fullSize: Long                      = (1L + self.end - self.start).max(0L)
  def excludeBelow(limit: Long): Interval = (self.start.max(limit) to self.end)
  def excludeAbove(limit: Long): Interval = (self.start to self.end.min(limit))
```

### Reversing an instruction on an interval

Next we need to understand how an interval can be run backwards through an
instruction.

First let's look at the arithmetic of reversing an instruction:

- $acc ← acc + 1$ would transform the output range
  $[10, 15]$ into $[10 - 1, 15 - 1] = [9, 14]$.
- $acc ← 1 - acc$ would transform the output range
  $[10, 15]$ into $[1-15, 1-10] = [-14, -9]$ (note we swap the
  start and end).

Next, consider the effect of conditions: They convert one output into two possible
inputs, either transformed (the condition was met) or unchanged (the
condition was not).

If the condition is false, the interval is unchanged.
Given an output range $[1, 10]$ and an instruction
$acc ← acc + 10\text{ if }acc < 5$, this passes the values $[5, 10]$ through
unchanged - that is the range $[1, 10]$ excluding anything below $5$.

If the condition is true, we need to combine the arithmetic above with
the range exclusion from the condition. Unlike the false case, we're not
excluding any values the condition matches, we're only including those that
it does.

### Implementing the interval reverse

Let's now consider how to implement this. Considering inputs
`interval: Interval` and `instruction: Instruction` we can
encode the case where the condition is false as follows: If the instruction
has a condition, then take our interval and exclude the parts
that the instruction would actual change.

```scala
val ifFalse: Option[Interval] = instruction.condition.map:
  case Less(b)    => interval.excludeBelow(b)
  case Greater(b) => interval.excludeAbove(b)
```

Note that we've added a method to `Instruction`:

```scala
enum Instruction:
  ...
  def condition: Option[Condition]
```

Next, reversing the arithmetic on an interval:

```scala
val input: Interval = instruction match
  case Add(a, _)      => (interval.start - a) to (interval.end - a)
  case Subtract(a, _) => (a - interval.end) to (a - interval.start)
```

Finally, applying the condition to this modified interval. If there is
no condition then the input is unchanged, otherwise we include only
those values admitted by the condition:

```scala
val ifTrue: Interval = instruction.condition.fold(input):
  case Less(b)    => input.excludeAbove(b - 1L)
  case Greater(b) => input.excludeBelow(b + 1L)
```

This gives us either one or two inputs that will generate the desired
output interval for this instruction.

### Reversing multiple intervals

We are modeling our values as `outputs: List[Interval]` so we need to apply
each instruction to all the intervals. For this we'll just use `flatMap`:

```scala
val inputs: List[Interval] = outputs.flatMap: interval =>
  val ifFalse = ...
  val ifTrue  = ...
  ifFalse ?: List(ifTrue)
```

This takes advantage of a helper for efficiently prepending an option
to a list:

```scala
extension [A](self: Option[A]) def ?:(aa: List[A]): List[A] = self.fold(aa)(_ :: aa)
```

### Combining intervals

This step is probably the most important one. Remember, reversing each
arithmetic instruction does not intrinsically generate an interval of numbers.
Each instruction in reverse just produces up to two input values for each
output value. An arbitrary set of instructions would just result in a sparse
constellation of input values. The instructions in this puzzle are specifically
constructed to produce adjacent numbers that _can_ be combined into intervals.

To do this, we will simply remove degenerate empty intervals, sort the
remaining ones, and as we iterate (another left fold), we'll combine adjacent
intervals that touch or overlap.

```scala
val combined: List[Interval] = inputs
  .filter(_.nonEmpty)
  .sortBy(_.start)
  .foldLeft(List.empty[Interval]):
    case (head :: tail, interval) if head.end >= interval.start - 1 =>
      (head.start to head.end.max(interval.end)) :: tail
    case (list, interval)                                           =>
      interval :: list
```

I specifically chose `List` in this case because it lends itself to efficient
and tidy pattern matching.

If we adopted a DIET such as cats-collections
[Diet](https://typelevel.org/cats-collections/diet.html) for our interval
list, then we would essentially get this behavior for free.

### Putting it all together

To put it all together, we start with the interval $[2026,2026]$, which is the
single output value we're interested in, and we run this backwards through
each of the instructions—this time, using `foldRight`. The answer to the puzzle
is then the number of values in all the resulting intervals:

```scala
val intervals = parse(input).foldRight(List(2026L to 2026L)): (instruction, outputs) =>
  val inputs = ...
  val combined = ...
  combined

intervals.map(_.fullSize).sum
```

## Full solution

The full solution is as follows:

```scala
import Instruction.*
import Condition.*

def part1(input: String): Long =
  parse(input).foldLeft(2026L):
    case (acc, Add(a, cond)) if cond.forall(_(acc))      => acc + a
    case (acc, Subtract(a, cond)) if cond.forall(_(acc)) => a - acc
    case (acc, _)                                        => acc
end part1

def part2(input: String): Long =
  val intervals = parse(input).foldRight(List(2026L to 2026L)): (instruction, outputs) =>
    val inputs = outputs.flatMap: interval =>
      val ifFalse = instruction.condition.map:
        case Less(b)    => interval.excludeBelow(b)
        case Greater(b) => interval.excludeAbove(b)
      val input   = instruction match
        case Add(a, _)      => (interval.start - a) to (interval.end - a)
        case Subtract(a, _) => (a - interval.end) to (a - interval.start)
      val ifTrue  = instruction.condition.fold(input):
        case Less(b)    => input.excludeAbove(b - 1L)
        case Greater(b) => input.excludeBelow(b + 1L)
      ifFalse ?: List(ifTrue)

    inputs
      .filter(_.nonEmpty)
      .sortBy(_.start)
      .foldLeft(List.empty[Interval]):
        case (head :: tail, interval) if head.end >= interval.start - 1 =>
          (head.start to head.end.max(interval.end)) :: tail
        case (list, interval)                                           =>
          interval :: list

  intervals.map(_.fullSize).sum
end part2

import scala.collection.immutable.NumericRange
type Interval = NumericRange.Inclusive[Long]

extension (self: Interval)
  def fullSize: Long                      = (1L + self.end - self.start).max(0L)
  def excludeBelow(limit: Long): Interval = (self.start.max(limit) to self.end)
  def excludeAbove(limit: Long): Interval = (self.start to self.end.min(limit))

extension [A](self: Option[A]) def ?:(aa: List[A]): List[A] = self.fold(aa)(_ :: aa)

enum Instruction:
  case Add(a: Long, condition: Option[Condition])
  case Subtract(a: Long, condition: Option[Condition])

  def condition: Option[Condition]
end Instruction

enum Condition:
  case Less(b: Long)
  case Greater(b: Long)

  def apply(acc: Long): Boolean = this match
    case Less(b)    => acc < b
    case Greater(b) => acc > b
end Condition

def parse(input: String): List[Instruction] =
  input.linesIterator.toList.collect:
    case s"acc = acc + ${Long(a)}"                 => Add(a, None)
    case s"acc = acc + ${Long(a)} ${Condition(c)}" => Add(a, Some(c))
    case s"acc = ${Long(a)} - acc"                 => Subtract(a, None)
    case s"acc = ${Long(a)} - acc ${Condition(c)}" => Subtract(a, Some(c))
    case unknown                                   => throw Error(unknown)

object Condition:
  def unapply(s: String): Option[Condition] = PartialFunction.condOpt(s):
    case s"if acc < ${Long(b)}" => Less(b)
    case s"if acc > ${Long(b)}" => Greater(b)

object Long:
  def unapply(string: String): Option[Long] = string.toLongOption
```

## Solutions from the community

- [Solution](https://github.com/merlinorg/advent-of-code/blob/main/src/main/scala/year2026/day11.scala) by [merlin](https://github.com/merlinorg)

Share your solution to the Scala community by editing this page.
You can even write the whole article! [Go here to volunteer](https://github.com/scalacenter/scala-advent-of-code/discussions/945)
