import Solver from "../../../../../website/src/components/Solver.js"

# Day 4: Perilous Pier

by [@javadocmd](https://github.com/JavadocMD)

## Puzzle description

https://adventofcode.com/2026/day/4

## Introduction

In this puzzle we're given a bunch of partially damaged barcodes and tasked with
finding the shortest pattern that, when repeated, could re-print each barcode. 
Barcodes are sequences of colors (from "roygbv"; the rainbow makes its second
appearance this season!). When a color is damaged, it's given as '?', and we
are free to match any color there. ("Those colors probably weren't important
anyway" the puzzle says; exactly the sort of reckless assumption-making I can
get behind!)

The puzzle also states that arbitrary extra colors at the end of the re-printed
barcode will be automatically trimmed off. Thus, it's okay to consider patterns
whose length does not evenly divide the length of the barcode being checked. 

Importantly, we just need to find the _length_ of the shortest theoretical
matching pattern (so we can add them all up for our answer). We don't have to 
get hung up trying to find actual patterns. For many barcodes there would be
multiple equivalent solutions anyway.

## Part 1

Now there are many clever solutions (see below) but not being particularly
clever hasn't stopped me from solving Advent of Code puzzles year after year, so
there's no need for that to stop us now.

We could start with the assumption that the shortest pattern works (length 1),
then check if that's true, and if not, we proceed to the next shortest
pattern (length 2), and so on. In other words, a simple search, stopping at our
first (shortest) solution. Of course in the worst case, there's always a
solution that is the full length of the barcode, so our stopping point is
well-bounded.

```scala
input.linesIterator
  .flatMap: barcode =>
    (1 to barcode.length).find(solutionExists(barcode.toList, _))
  .sum
```

(Why `barcode.toList`? I dunno; I just think Lists are neat.)

How do we know if a solution exists of length N? We could break the barcode up
into segments of length N and see if one pattern will match all segments.

Great; but how do we find a pattern that matches all segments? Very simply,
given a proposed pattern segment and a barcode segment of the same length (or
shorter) to test against, we just need to compare character by character to see
if they match. Equal colors match, and any color matches a question mark.

If we did this naively, though, we might find a pattern which matches each
segment individually, but not all segments at once! (Ask me how I know.) Thus as
we check each segment we might have to update the pattern where it has to be
more restrictive. For example, pattern "?r" matches segment "y?", but it must
become "yr" for the purposes of matching the remaining segments. This sounds
like a job for recursion! (You know how they say when you have a hammer, every
problem looks like a nail? Well when you have recursion, every problem is
recursion.)

```scala
def matches(pattern: List[Char], test: List[Char]): Option[List[Char]] =
  @tailrec
  def recurse(pairs: List[(Char, Char)], acc: List[Char] = Nil): Option[List[Char]] =
    pairs match
      case Nil                      => Some(acc.reverse)
      case (a, b) :: tail if a == b => recurse(tail, a :: acc)
      case ('?', b) :: tail         => recurse(tail, b :: acc)
      case (a, '?') :: tail         => recurse(tail, a :: acc)
      case _                        => None

  recurse(pairs = pattern.zipAll(test, '?', '?'))
```

`zipAll` nicely handles the case where the test pattern is shorter than the
proposed pattern, which we handle by filling with '?'. (Remember, extra colors
get trimmed so they can be anything.) In practice we won't have to worry about
the case where `pattern` is shorter than `test`.

Now let's apply our match function. We can just take the first N characters as
the proposed pattern, and then see if that matches the rest of the segments,
allowing our pattern to become more restrictive (if it must) as we go along the
sequence. This version uses recursion to stop considering segments as soon as
the match fails (returning None):

```scala
def solutionExists(barcode: List[Char], length: Int): Boolean =
  @tailrec
  def recurse(pattern: List[Char], remaining: List[List[Char]]): Boolean =
    remaining match
      case Nil => true
      case head :: tail =>
        matches(pattern, head) match
          case Some(nextPattern) => recurse(nextPattern, tail)
          case None              => false

  val chunks = barcode.grouped(length).toList
  recurse(chunks.head, chunks.tail)
```

This is a little bulky, but looks a lot nicer if you define a helper method.
We just need something like `foldLeft` that halts if it hits None; enter
`foldLeftOption`:

```scala
extension [A](these: List[A])
  def foldLeftOption[B](z: B)(op: (B, A) => Option[B]): Option[B] =
    @tailrec
    def recurse(xs: List[A], acc: B): Option[B] = xs match
      case Nil => Some(acc)
      case head :: tail =>
        op(acc, head) match
          case Some(next) => recurse(tail, next)
          case None       => None

    recurse(these, z)

def solutionExists(barcode: List[Char], length: Int): Boolean =
  val chunks = barcode.grouped(length).toList
  chunks.tail.foldLeftOption(chunks.head)(matches).isDefined
```

And that's it. About 50 ms later we have our solution.

## Part 2

In Part 2 we find out that, oh no, these aren't individual barcodes at all, but
actually one long barcode! Otherwise the parameters of the puzzle are the same.
Now you might get worried and think, maybe this is where it would pay off to be
really clever. But it turns out there is no need. After adjusting the input a
bit, our Part 1 solution tackles this in under 500 ms.

```scala
val barcode = input.replaceAllLiterally("\n", "")
(1 to barcode.length).find(solutionExists(barcode.toList, _)).get
```

Good enough for North Pole work!

## Final Code

Putting it all together in proper order:

```scala
/** Does the `pattern` barcode match the `test` segment?
  * @return
  *   The least-specific pattern that matches both segments,
  *   or None if there is no match.
  */
def matches(pattern: List[Char], test: List[Char]): Option[List[Char]] =
  @tailrec
  def recurse(pairs: List[(Char, Char)], acc: List[Char] = Nil): Option[List[Char]] =
    pairs match
      case Nil                      => Some(acc.reverse)
      case (a, b) :: tail if a == b => recurse(tail, a :: acc)
      case ('?', b) :: tail         => recurse(tail, b :: acc)
      case (a, '?') :: tail         => recurse(tail, a :: acc)
      case _                        => None

  recurse(pairs = pattern.zipAll(test, '?', '?'))

extension [A](these: List[A])
  def foldLeftOption[B](z: B)(op: (B, A) => Option[B]): Option[B] =
    @tailrec
    def recurse(xs: List[A], acc: B): Option[B] = xs match
      case Nil => Some(acc)
      case head :: tail =>
        op(acc, head) match
          case Some(next) => recurse(tail, next)
          case None       => None

    recurse(these, z)

/** Does this barcode have a solution of the given length? */
def solutionExists(barcode: List[Char], length: Int): Boolean =
  val chunks = barcode.grouped(length).toList
  chunks.tail.foldLeftOption(chunks.head)(matches).isDefined

def part1(input: String): Long =
  input.linesIterator
    .flatMap: barcode =>
      (1 to barcode.length).find(solutionExists(barcode.toList, _))
    .sum

def part2(input: String): Long =
  val barcode = input.replaceAllLiterally("\n", "")
  (1 to barcode.length).find(solutionExists(barcode.toList, _)).get
```

## Solutions from the community
- [Solution](https://codeberg.org/nichobi/adventofcode/src/branch/main/2026/04/solution.scala) by [Nicholas Boyd Isacsson](https://codeberg.org/nichobi)

- [Solution](https://github.com/Jannyboy11/AdventOfCode2026/blob/master/src/main/scala/day04/Day04.scala) by [Jan Boerman](https://x.com/JanBoerman95)
- [Writeup](https://project.bulbyvr.net/aoc-writeups/2026/day04.html) by [BulbyVR](https://github.com/TheDrawingCoder-Gamer)
- [Solution](https://github.com/YannMoisan/advent-of-code/blob/master/2026/src/main/scala/Day4.scala) by [Yann Moisan](https://github.com/YannMoisan)
- [Solution](https://github.com/Philippus/adventofcode/blob/main/src/main/scala/adventofcode2026/Day04.scala) by [Philippus Baalman](https://github.com/philippus)
- [Solution](https://github.com/merlinorg/advent-of-code/blob/main/src/main/scala/year2026/day04.scala) by [merlin](https://github.com/merlinorg)
- [Solution](https://github.com/bishabosha/advent-of-code-2026/blob/main/day04.scala) by [Jamie Thompson](https://github.com/bishabosha)

Share your solution to the Scala community by editing this page.
You can even write the whole article! [Go here to volunteer](https://github.com/scalacenter/scala-advent-of-code/discussions/945)
