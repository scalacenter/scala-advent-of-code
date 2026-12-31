import Solver from "../../../../../website/src/components/Solver.js"

# Day 1: Dusty Shed

by [@philippus](https://github.com/philippus)

## Puzzle description

https://adventofcode.com/2026/day/1

## Solution Summary

1. Parse the input into a sequence of `Long` values.
2. Order the list
3. Take the 3 most (and in part 2 least) common IDs in the list
4. Multiply them

### Parsing

Our parser iterates over the lines, each line of the input contains a number, so we can use `map` to convert the `String`s into `Long`s.
As we are asked to perform multiplications on these numbers, we use a `Long` and not an `Int` to be on the safe side.

```scala
def parse(input: String): Seq[Long] =
  input
    .linesIterator
    .map(_.toLong)
    .toSeq
```

### Part 1

We are asked to find and multiply the 3 most common IDs in the list, for this we can make use of the various methods that exist in the collection library.

We can use a combination of `groupMapReduce` and the `identity` function to change the list of IDs into a map from ID to the number of occurrences of the ID in the list.
To make it easier to read we hide this implementation behind an `occurrences` extension method.

Since maps are unordered we need to change it into a sequence, and then we can sort the list by the number of occurrences and then take the last 3 ID's in the list and multiplying them using `product`.

```scala
extension (values: Seq[Long])
  def occurrences: Map[Long, Int] =
    values.groupMapReduce(identity)(_ => 1)(_ + _)

def part1(input: String): Long =
  val values = parse(input)
  values
    .occurrences
    .toSeq
    .sortBy(_._2)
    .takeRight(3)
    .map(_._1)
    .product
```

### Part 2

In the second part we are asked to multiply the 3 _least_ common IDs, for this we can use almost the exact same method.
Except instead of using `takeRight(3)` we use `take(3)` taking the first 3 IDs from the list.

```scala
def part2(input: String): Long =
  val values = parse(input)
  values
    .occurrences
    .toSeq
    .sortBy(_._2)
    .take(3)
    .map(_._1)
    .product
```

## Solutions from the community

- [Solution](https://github.com/Philippus/adventofcode/blob/main/src/main/scala/adventofcode2026/Day01.scala) by [Philippus Baalman](https://github.com/philippus)
- [Writeup](https://project.bulbyvr.net/aoc-writeups/2026/day01.html) by [BulbyVR](https://github.com/TheDrawingCoder-Gamer)
- [Solution](https://codeberg.org/nichobi/adventofcode/src/branch/main/2026/01/solution.scala) by [nichobi](https://codeberg.org/nichobi)
- [Solution](https://github.com/Jannyboy11/AdventOfCode2026/blob/master/src/main/scala/day01/Day01.scala) by [Jan Boerman](https://x.com/janboerman95)
- [Solution](https://github.com/omar-s-ta/advent-of-code/blob/main/scala/src/main/scala/year2026/Day01.scala) by [Omar Saber](https://github.com/omar-s-ta)
- [Solution](https://github.com/YannMoisan/advent-of-code/blob/master/2026/src/main/scala/Day1.scala) by [Yann Moisan](https://github.com/YannMoisan)
- [Solution](https://github.com/bishabosha/advent-of-code-2026/blob/main/day01.scala) by [Jamie Thompson](https://github.com/bishabosha)
- [Solution](https://github.com/w-r-z-k/aoc2026/blob/main/src/main/scala/Day01.scala) by [Richard W](https://github.com/w-r-z-k)
- [Solution](https://github.com/merlinorg/advent-of-code/blob/main/src/main/scala/year2026/day01.scala) by [merlin](https://github.com/merlinorg)

Share your solution to the Scala community by editing this page.
You can even write the whole article! [Go here to volunteer](https://github.com/scalacenter/scala-advent-of-code/discussions/945)
