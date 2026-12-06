import Solver from "../../../../../website/src/components/Solver.js"

# Day 3: Foggy Forest
by [Nicholas Boyd Isacsson](https://nichobi.com)

## Puzzle description

https://adventofcode.com/2026/day/3

## Solution summary

- Parse the input into a grid of booleans, with true for trees and false for ground
- To solve, iterate through every tree, searching for potential second corners in the square.
- To avoid counting the same square twice, limit what trees will be tried as a second corner:
  - In Part 1, we look for a second corner further to the right on the same row.
  - In Part 2, we look for a second corner further to the right, on the same row or below.
- Once we have two corners, use the distance between them to calculate where the remaining two corners would be. If both coordinates contain trees, we've found a square.

## Parsing
### Data model
To solve this puzzle, we'll need to both be able to iterate through all the trees in the map and check whether there is a tree at specific coordinates.
As a utility, we can define a class representing the forest:
```scala
class Forest(map: Vector[Vector[Boolean]]):
```

Its internal representation is a 2d vector of the provided map, where trees are represent as `true` and empty ground as `false`.

We define two utility methods:
- `hasTree` takes an `x` and `y` coordinate as int, and returns true if the coordinate has a tree on it.
  We use lift to avoid exceptions for coordinates outside the map, and instead return false for such coordinates.
- `trees` is a sequence of the coordinates of every tree, which we get by looping through all possible indices and checking if they contain a tree.
  We use a named tuple for the coordinates, so we can reference them as `x` and `y`.

```scala
  def hasTree(x: Int, y: Int): Boolean =
    map.lift(y).flatMap(_.lift(x)).getOrElse(false)

  val trees: Seq[(x: Int, y: Int)] =
    for
      y <- map.indices
      x <- map(y).indices
      if map(y)(x)
    yield (x, y)
```

To parse we split the input string into lines, then map each character to `true` and `false` as defined above, then turn the sequences into vectors.
We then pass this 2d vector to the `Forest` constructor.
Vectors will give us better performance than Lists for lookups at arbitrary coordinates.

```scala
def parse(input: String) = Forest:
  input
    .split("\n")
    .map:
      _.map:
        case '#' => true
        case '.' => false
      .toVector
    .toVector
```
## Part 1
```
1...2
.....
.....
.....
3...4
```
For Part 1, we need to count how many occurences there are of 4 trees making up a square within the grid.
By looking at the first example map, we can see that each square consists of 4 trees, two of which are on the same row. The other two are located directly below the first two, at the same distance downwards as the distance between tree 1 and 2.
We can find these squares by using a for-yield statement, starting by looking for potential squares based on finding two trees on the same row, `t1` and `t2`.
To avoid counting the same square twice, we require that `t2` is located to the right of `t1`.

Once we have two potential corners, we can calculate the distance between them by subtracting their `x` coordinates.
Now we just have to check if there are trees at the same distance below both `t1` and `t2`.
If there is, we've found a square, and we yield `1`.
By summing up the yielded values, we get the total number of squares in the forest.
```scala
def part1(forest: Forest): Int =
  (for
    t1 <- forest.trees
    t2 <- forest.trees
    if t2.y == t1.y && t2.x > t1.x
    side = t2.x - t1.x
    if forest.hasTree(t1.x, t1.y + side) && forest.hasTree(t2.x, t2.y + side)
  yield 1).sum
```

## Part 2
In Part 2, the squares can also be tilted.
We use the same basic method as in Part 1, where we look for pairs of potential corners, but in this case we now need to look for `t2` not only in the same row, but at any row equal or lower than `t1`.
Instead of a single distance value, we now have both a `dx` and `dy`, representing the difference in the x and y coordinates respectively.

```
.1...
....2
.....
3....
...4.
```
By looking at the second example given (with corners numbered), we can see that the third and fourth corners of the square can be found from the first and second points by subtracting `dy` from the `x` coordinate and adding `dx` to the `y` coordinate.
I.e. to find `t3` from `t1`, we move one step to the left instead of down and three steps down instead of right.
The rest of the solution is the same as in Part 1.
```scala
def part2(forest: Forest): Int =
  (for
    t1 <- forest.trees
    t2 <- forest.trees
    if t2.y >= t1.y && t2.x > t1.x
    dx = t2.x - t1.x
    dy = t2.y - t1.y
    if forest.hasTree(t1.x - dy, t1.y + dx)
      && forest.hasTree(t2.x - dy, t2.y + dx)
  yield 1).sum
```

## Final code
```scala
class Forest(map: Vector[Vector[Boolean]]):
  def hasTree(x: Int, y: Int): Boolean =
    map.lift(y).flatMap(_.lift(x)).getOrElse(false)

  val trees: Seq[(x: Int, y: Int)] =
    for
      y <- map.indices
      x <- map(y).indices
      if map(y)(x)
    yield (x, y)

def parseInput(input: String) = Forest:
  input
    .split("\n")
    .map:
      _.map:
        case '#' => true
        case '.' => false
      .toVector
    .toVector

def part1(forest: Forest): Int =
  (for
    t1 <- forest.trees
    t2 <- forest.trees
    if t2.y == t1.y && t2.x > t1.x
    side = t2.x - t1.x
    if forest.hasTree(t1.x, t1.y + side) && forest.hasTree(t2.x, t2.y + side)
  yield 1).sum

def part2(forest: Forest): Int =
  (for
    t1 <- forest.trees
    t2 <- forest.trees
    if t2.y >= t1.y && t2.x > t1.x
    dx = t2.x - t1.x
    dy = t2.y - t1.y
    if forest.hasTree(t1.x - dy, t1.y + dx)
      && forest.hasTree(t2.x - dy, t2.y + dx)
  yield 1).sum
```

## Solutions from the community

- [Solution](https://github.com/Philippus/adventofcode/blob/main/src/main/scala/adventofcode2026/Day03.scala) by [Philippus Baalman](https://github.com/philippus)
- [Solution](https://scastie.scala-lang.org/johnduffell/pK62cPTrQou3F4XoUC2g5g/33) by [johnduffell](https://github.com/johnduffell)
- [Solution](https://codeberg.org/nichobi/adventofcode/src/branch/main/2026/03/solution.scala) by [Nicholas Boyd Isacsson](https://codeberg.org/nichobi)
- [Solution](https://github.com/bishabosha/advent-of-code-2026/blob/main/day03.scala) by [Jamie Thompson](https://github.com/bishabosha/)
- [Solution](https://github.com/YannMoisan/advent-of-code/blob/master/2026/src/main/scala/Day3.scala) by [Yann Moisan](https://github.com/YannMoisan)
- [Solution](https://github.com/Jannyboy11/AdventOfCode2026/blob/master/src/main/scala/day03/Day03.scala) by [Jan Boerman](https://x.com/JanBoerman95)
- [Writeup](https://project.bulbyvr.net/aoc-writeups/2026/day03.html) by [BulbyVR](https://github.com/TheDrawingCoder-Gamer)
- [Solution](https://github.com/merlinorg/advent-of-code/blob/main/src/main/scala/year2026/day03.scala) by [merlin](https://github.com/merlinorg)

Share your solution to the Scala community by editing this page.
You can even write the whole article! [Go here to volunteer](https://github.com/scalacenter/scala-advent-of-code/discussions/945)
