import Solver from "../../../../../website/src/components/Solver.js"

# Day 5: Rhythmic Factory

by [@merlinorg](https://github.com/merlinorg)

## Puzzle description

https://adventofcode.com/2026/day/5

## Overview of problem

This challenge is asking you to explore the space of values that
can be reached by pushing buttons on a fancy microwave. We will
solve it by modeling and parsing the buttons, and then performing
the prescribed searches.

## Modeling the buttons

We can use an `enum` to model the different buttons:

```scala
enum Button:
  case Append(a: Int)
  case Multiply(a: Int)
  case Divide(a: Int)
  case Replace(a: Int, b: Int)
  case Octal
  case Backspace
```

## Parsing the buttons

The buttons are supplied as a space-separated list of tokens
such as `[0] [*11]`. We can parse this by splitting the
input on space and parsing each value using [string interpolator
pattern matching](https://docs.scala-lang.org/scala3/book/string-interpolation.html).
We include a gauche `throw` for the unknown case rather than using
`collect` and silently dropping parse failures—it is
better to catch this type of mistake early on.

```scala
def parse(input: String): Array[Button] =
  input
    .split(' ')
    .map:
      case s"[${Int(a)}]"            => Append(a)
      case s"[*${Int(a)}]"           => Multiply(a)
      case s"[/${Int(a)}]"           => Divide(a)
      case s"[${Int(a)}->${Int(b)}]" => Replace(a, b)
      case s"[oct]"                  => Octal
      case s"[bksp]"                 => Backspace
      case unknown                   => throw Error(unknown)
```

This parser uses a helper to parse integer values; this helps
us be precise in what we accept:

```scala
object Int:
  def unapply(string: String): Option[Int] = string.toIntOption
```

## Evaluating the buttons

The effects of the buttons on the displayed value are a combination
of arithmetic and string replacement operations. We choose to model
the displayed value as a `Long` which makes arithmetic easy and
protects us from [integer overflow](https://en.wikipedia.org/wiki/Integer_overflow),
which is common in Advent of Code problems.

We will implement an `update` method on the `Button` enum to compute
a new value according to the specified rules:

```scala
enum Button:
  def update(value: Long): Long = this match
    case Append(i)     => s"$value$i".toLong
    case Multiply(i)   => value * i
    case Divide(i)     => value / i
    case Replace(a, b) => value.toString.replace(a.toString, b.toString).toLong
    case Octal         => value.toOctalString.toLong
    case Backspace     => value / 10
```

## Part 1

Part 1 asks us to sum all the distinct values that are reachable
after pressing three buttons on the microwave.

With $B$ buttons, the exponential search space is bounded by $B^n$ for $n$ button presses
(for each value, a button press can lead to $B$ potential new values).
While this does grow rapidly, after only three presses there are at
most 729 values for 9 buttons (the input) so performance is not a concern.

### Solution overview

We will solve this part using a `Set` of the values possible after
a given number of button presses, and an [`Iterator`](https://www.scala-lang.org/api/3.x/scala/collection/Iterator.html)
whose [`iterate`](https://www.scala-lang.org/api/3.x/scala/collection/Iterator$.html#iterate-589) method allows us to step through these sets of values.

`Iterator.iterate[A](a: A)(f: A => A): Iterator[A]` takes an initial value `a` of
type `A` and a function `f` from `A => A`, and returns a lazy iterator
over all of the values that result from repeatedly applying
`f` to `a`: `a`, `f(a)`, `f(f(a))` and so forth.

- In our case, the type `A` will be `Set[Long]`, the set of all values reached
  by the button presses so far.
- Our initial value `a` will be `Set(0L)`, the displayed value after
  no button presses.
- Our step function `f` will be the result of applying all the buttons
  to all the values in the set.

We will then discard the first three values of the iterator (the state
after zero, one and two button presses) and sum all the values in the
next resulting set.

```scala
def part1(input: String): Long =
  val buttons = parse(input)
  Iterator
    .iterate(Set(0L)): values =>
      for
        value  <- values
        button <- buttons
      yield button.update(value)
    .drop(3)
    .next()
    .sum
```

### A recursive alternative

This solution is largely equivalent to a recursive function, as below.
Recursive solutions can be hazardous in Advent of Code as deep search
spaces can lead to [stack overflow](https://en.wikipedia.org/wiki/Stack_overflow),
although not at depth 3, and not in a tail-recursive function like this.

```scala
  @tailrec def loop(values: Set[Long], depth: Int): Set[Long] =
    if depth == 3 then values
    else loop(values.flatMap(v => buttons.map(_.update(v))), 1 + depth)
  loop(Set(0L), 0).sum
```

## Part 2

Part 2 asks us to sum all the possible values that can be reached after any
number of button presses, with the added constraint that values can be no more
then 4 digits in length. This is an example of a [flood fill](https://en.wikipedia.org/wiki/Flood_fill)
problem—it is analogous to filling every point that can be reached from
an initial origin.

Classically, you can solve floodfill with either recursion or a queue. We
will take the queue approach, leveraging an immutable
[`Queue`](https://www.scala-lang.org/api/3.x/scala/collection/immutable/Queue.html),
and another method of `Iterable`, [`unfold`](https://www.scala-lang.org/api/3.x/scala/collection/Iterator$.html#unfold-e8a).

`Iterator.unfold[A, S](s: S)(f: S => Option[(A, S)]): Iterator[A]` takes
two types, `S` the internal state and `A` the output value type, an initial
state `s`, and a function from the current state to both the next state `S`
and an `A` to emit. Iteration ends when `None` is returned.

- In our case, the output type `A` will be `Long`—we will emit each display
value that we encounter.
- Our state type `S` will be `(Queue[Long], Set[Long])`, a queue of all the
display values that we have yet to explore, and a set of all the values that
we have previously enqueued.
- Our initial state `s` is a queue of the lone element `0L` (the starting
display value) and `Set(0L)`.
- Our step function will pop the front off the queue and emit it with
the next state.
  - We find all the next values that pushing a button can generate.
  - We discard any values of more than four digits.
  - We turn these into a set to eliminate duplicates.
  - We discard any values that we have seen already.
  - Our next queue is the new values enqueued onto the the current queue.
  - Our next set is the union of the values enqueued so far and the new values.
  - If the queue is empty, `dequeueOption` return `None` and the iterator ends.
- The iterator emits all possible values so we can simply sum them.

```scala
def part2(input: String): Long =
  val buttons = parse(input)
  Iterator
    .unfold((Queue(0L), Set(0L))): (queue, seen) =>
      queue.dequeueOption.map: (value, tail) =>
        val nextValues = buttons
          .map(button => button.update(value))
          .filter(value => value < 10000)
          .toSet
          .filterNot(seen)
        (value, (tail.enqueueAll(nextValues), seen ++ nextValues))
    .sum
```

### A recursive solution

This also lends itself to a terse recursive solution where we
iterate on pressing buttons until the set of values encountered
stops changing. This is tail recursive, so stack safe. If we used
a non tail-recursive solution, it would crash with a stack overflow.

```scala
  @tailrec def loop(values: Set[Long], prior: Set[Long]): Set[Long] =
    if values.size == prior.size then values
    else loop(values ++ values.flatMap(v => buttons.map(_.update(v)).filter(_ < 10000)), values)
  loop(Set(0L), Set.empty).sum
```

We can also solve this problem using very similar code to part
one, stepping through an `Iterator` until the set stops changing, but
that would be no fun.

## Full solution

The full solution is as follows:

```scala
import scala.annotation.tailrec
import scala.collection.immutable.Queue

import Button.*

def part1(input: String): Long =
  val buttons = parse(input)
  Iterator
    .iterate(Set(0L)): values =>
      for
        value  <- values
        button <- buttons
      yield button.update(value)
    .drop(3)
    .next()
    .sum
end part1

def part1Alt(input: String): Long =
  val buttons = parse(input)
  @tailrec def loop(values: Set[Long], depth: Int): Set[Long] =
    if depth == 3 then values
    else loop(values.flatMap(v => buttons.map(_.update(v))), 1 + depth)
  loop(Set(0L), 0).sum
end part1Alt

def part2(input: String): Long =
  val buttons = parse(input)
  Iterator
    .unfold((Queue(0L), Set(0L))): (queue, seen) =>
      queue.dequeueOption.map: (value, tail) =>
        val nextValues = buttons
          .map(button => button.update(value))
          .filter(value => value < 10000)
          .toSet
          .filterNot(seen)
        (value, (tail.enqueueAll(nextValues), seen ++ nextValues))
    .sum
end part2

def part2Alt(input: String): Long =
  val buttons = parse(input)
  @tailrec def loop(values: Set[Long], prior: Set[Long]): Set[Long] =
    if values.size == prior.size then values
    else loop(values ++ values.flatMap(v => buttons.map(_.update(v)).filter(_ < 10000)), values)
  loop(Set(0L), Set.empty).sum
end part2Alt

enum Button:
  case Append(a: Int)
  case Multiply(a: Int)
  case Divide(a: Int)
  case Replace(a: Int, b: Int)
  case Octal
  case Backspace

  def update(value: Long): Long = this match
    case Append(i)     => value * 10 + i
    case Multiply(i)   => value * i
    case Divide(i)     => value / i
    case Replace(a, b) => value.toString.replace(a.toString, b.toString).toLong
    case Octal         => value.toOctalString.toLong
    case Backspace     => value / 10
end Button

def parse(input: String): Array[Button] =
  input
    .split(' ')
    .map:
      case s"[${Int(a)}]"            => Append(a)
      case s"[*${Int(a)}]"           => Multiply(a)
      case s"[/${Int(a)}]"           => Divide(a)
      case s"[${Int(a)}->${Int(b)}]" => Replace(a, b)
      case s"[oct]"                  => Octal
      case s"[bksp]"                 => Backspace
      case unknown                   => throw Error(unknown)
end parse

object Int:
  def unapply(string: String): Option[Int] = string.toIntOption
```

## Solutions from the community

- [Solution](https://github.com/Philippus/adventofcode/blob/main/src/main/scala/adventofcode2026/Day05.scala) by [Philippus Baalman](https://github.com/philippus)
- [Solution](https://github.com/Jannyboy11/AdventOfCode2026/blob/master/src/main/scala/day05/Day05.scala) by [Jan Boerman](https://x.com/JanBoerman95)
- [Solution](https://github.com/YannMoisan/advent-of-code/blob/master/2026/src/main/scala/Day5.scala) by [Yann Moisan](https://github.com/YannMoisan)
- [Solution](https://codeberg.org/nichobi/adventofcode/src/branch/main/2026/05/solution.scala) by [Nicholas Boyd Isacsson](https://codeberg.org/nichobi)
- [Solution](https://github.com/bishabosha/advent-of-code-2026/blob/main/day05.scala) by [Jamie Thompson](https://github.com/bishabosha)
- [Solution](https://github.com/merlinorg/advent-of-code/blob/main/src/main/scala/year2026/day05.scala) by [merlin](https://github.com/merlinorg)
- [Solution](https://github.com/omar-s-ta/advent-of-code/blob/main/scala/src/main/scala/year2026/Day05.scala) by [Omar Saber](https://github.com/omar-s-ta)

Share your solution to the Scala community by editing this page.
You can even write the whole article! [Go here to volunteer](https://github.com/scalacenter/scala-advent-of-code/discussions/945)
