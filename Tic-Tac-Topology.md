I like the idea of using this game as my go-to for all programming systems. As such I won't describe the theory of the game here in a totally introductory way. Instead I'll later make a description of the game and put it somewhere more global. If I ever figure out an analysis of it I'll put it there too. Here I'll just describe enough to get the game coded up and working.

I have to start by designing its build. It's a tic-tac-toe game with an extra rule involving topological quotients (i.e. portals). After a little thought it will be more fun (and quite possibly better) to build this game locally, i.e. to define tiles, rather than globally defining the board first.

# Board Structure

A tile is a square with some data. Here's a square:
```
          o-------o
          |       |
          |   X   |
          |       |
          o-------o
```

It's important that we consider the area inside (the `X`), the 4 edges (line segments), and the 4 corners in our picture. I want the game to never expose the corner data to the user, but they are important while considering the allowable moves for continuity reasons. For completeness, an edge takes one of these forms:
```
         X            X
     o-------o    o-------o
                      X
```

Edges can appear rotated in the board but when I say "edge" I mean just the line, its two endpoints, and whatever squares are attached, so the rotation doesn't matter. A corner is an endpoint and it can look like any of the following, depending on board setup, again where rotation doesn't matter:
```
        X |        X |        X |        X |        X | X
        --o        --o        --o--      --o--      --o--
                   X |          | X      X | X      X | X
```

I want this game to be built localized with respect to the tile insides, so the `X`s in the diagram. A board will consist of T tiles arranged in an array. In the classic game, `T=9`. In a rectangular game (like the one I intend to build), `T=width*height`. But it's defined local to the tiles, so in theory T can be any number. It could even be infinite, but let's save that for another day. All I'm saying is start with T separate squares, each with an id starting at 0 and going up. Right now they are completely unrelated to each other, they are just independent squares.

We number the edges of the square 0-1 starting at the top and going clockwise. In picture form a square looks like
```
       o---0---o
       |       |
       3   X   1
       |       |
       o---2---o
```

In object form a square looks like
```
{
  id: *number*,
  edges: [
    *object*,
    *object*,
    *object*,
    *object*
  ]
}
```

Whatever data we assign to the edges will be stored in the appropriate position in this array.

Out board consists of an array of square objects. The id of each square is its index in this array. At first the squares are independent, but we want to glue them together into a board so we can play a game on it. This is what topological quotienting is, it's the theory of gluing. The same process which turns these squares into a board is what will be available to the players as a move in-game.

Let's start with the simplest case. Suppose we have two squares and we want to glue them like this:
```
          o-------o  o-------o      o-------o-------o
          |       |  |       |      |       |       |
          |   0   |  |   1   | ==>  |   0   |   1   |
          |       |  |       |      |       |       |
          o-------o  o-------o      o-------o-------o
```

How do we do this? Look at the squares independently, keeping track of the edges.
```
          o---0---o  o---0---o      o---0---o---0---o
          |       |  |       |      |       |       |
          3   0   1  3   1   1 ==>  3   0   |   1   1
          |       |  |       |      |       |       |
          o---2---o  o---2---o      o---2---o---2---o
```

Square 0's edge 1 and square 1's edge 3 were glued together into one edge. We can represent this in object form like so:
```
board = [
  {
    id: 0,
    edges: [
      null,
      {square: 1, edge: 3},
      null,
      null
    ]
  }, {
    id: 1,
    edges: [
      null,
      null,
      null,
      {square: 0, edge: 1}
    ]
  }
]
```

Any unglued edge is given the value `null`, and any glued edge has an object which records which square is the other side of the gluing and on which edge. There's a problem here, though, because this is ambiguous. This describes both situations below:
```
          o---0---o---0---o      o---0---o---2---o
          |   ^   |   ^   |      |   ^   |       |
          3   0   |   1   1  or  3   0   |   1   1
          |       |       |      |       |   V   |
          o---2---o---2---o      o---2---o---0---o
```

The first case is the simple place-adjacent-and-glue, and the second case involves flipping (not rotating) square 1 upside down, so the front and back exchange, and then rotating and gluing.

Thus we introduce one more datum: the boolean `flipped`. Here is the process for determining if the gluing counts as flipped: imagine an arrow on each edge of the square pointing clockwise. Specifically, the edges point `0-> 1-> 2-> 3-> 0`. Watch what happens:
```
          o->-0->-o  o->-0->-o      o---0---o---0---o
          ^       V  ^       V      |       |       |
          3   0   1  3   1   1 ==>  3   0   |   1   1
          ^       V  ^       V      |       |       |
          o-<-2-<-o  o-<-2-<-o      o---2---o---2---o
```

This gluing was done so that the glued arrows were pointing opposite directions, so we say this gluing is unflipped. The other case is flipped because the arrows agree.
```
          o->-0->-o  o-<-2-<-o      o---0---o---2---o
          ^       V  V       ^      |       |       |
          3   0   1  3   1   1 ==>  3   0   |   1   1
          ^       V  V       ^      |       |       |
          o-<-2-<-o  o->-0->-o      o---2---o---0---o
```

Note that the second square's arrows are actually going counter-clockwise. That's because we flipped the paper over. The arrows always follow the edge numbers, not the clock direction.

This gluing can be stored as the data
```
board = [
  {
    id: 0,
    edges: [
      null,
      {square: 1, edge: 3, flipped: false},
      null,
      null
    ]
  }, {
    id: 1,
    edges: [
      null,
      null,
      null,
      {square: 0, edge: 1, flipped: false}
    ]
  }
]
```

To make a 2x2 board we can do this:
```
        o-------o-------o
        |   0   |   0   |
        |3  0  1|3  1  1|
        |   2   |   2   |
        o-------o-------o
        |   0   |   0   |
        |3  2  1|3  3  1|
        |   2   |   2   |
        o-------o-------o
```
which would be represented as
```
board = [
  {
    id: 0,
    edges: [
      null,
      {square: 1, edge: 3, flipped: false},
      {square: 2, edge: 0, flipped: false},
      null
    ]
  }, {
    id: 1,
    edges: [
      null,
      null,
      {square: 3, edge: 0, flipped: false},
      {square: 0, edge: 1, flipped: false}
    ]
  }, {
    id: 2,
    edges: [
      {square: 0, edge: 2, flipped: false},
      {square: 3, edge: 3, flipped: false},
      null,
      null
    ]
  }, {
    id: 3,
    edges: [
      {square: 1, edge: 2, flipped: false},
      null,
      null,
      {square: 2, edge: 1, flipped: false}
    ]
  }
]
```

This is very much not the only way to make this board though. We could rotate any of the squares, exchange some, flip some, etc. The following board is just as valid:
### Example-Board
```
        o-------o-------o
        |   0   |   0   |
        |3  0  1|1  2  3|
        |   2   |   2   |
        o-------o-------o
        |   1   |   0   |
        |0  1  2|3  3  1|
        |   3   |   2   |
        o-------o-------o
```
which would be represented as
```
board = [
  {
    id: 0,
    edges: [
      null,
      {square: 2, edge: 1, flipped: true},
      {square: 1, edge: 1, flipped: false},
      null
    ]
  }, {
    id: 1,
    edges: [
      null,
      {square: 0, edge: 2, flipped: false},
      {square: 3, edge: 3, flipped: false},
      null
    ]
  }, {
    id: 2,
    edges: [
      null,
      {square: 0, edge: 1, flipped: true},
      {square: 3, edge: 0, flipped: true},
      null
    ]
  }, {
    id: 3,
    edges: [
      {square: 2, edge: 2, flipped: true},
      null,
      null,
      {square: 1, edge: 2, flipped: false}
    ]
  }
]
```

# Moves

Game starts with an empty board. Specifically, some number of tiles is chosen and they are glued together into a board by the computer before the game starts. Also players are given ids, so player 1, player 2, etc. We allow for several players because why not? Player 0 is reserved as default empty space.

Each tile at any point is claimed by one and only one player. This is stored just in the `player` property of the tile as the number of the player which owns the tile.

A player has two options for a move:

- Place Marker: Take any tile which is empty and claim it. Change that tile's `player` from `0` to your id. This ends your turn.
- Topologize: Choose one tile which you have claimed and unclaim it. Turn its `player` from your id to `0`. Then glue your choice of boundary edges together.

A move is only valid if it can be completed, i.e. you can't unclaim a tile if there are no available boundary gluings.

There is a configurable rule about if you can't move. Either you win, lose, or the game keeps playing, depending on rule configuration.

# Streaks

The classic tic-tac-toe is won when one player builds a streak of 3. This game is won the same way, except the winning length is configurable in the rules and can be any positive number. Streaks are maximal length sequences of tiles formed by following one direction (up, down, left, right, any of the four diagonals). The only part we need to specify here is how to traverse a direction, since our board consists of independent tiles.

Let's draw the square with some labels for directional aid:
```
          0---0---1
          |       |
          3   X   1
          |       |
          3---2---2
```

Think of each direction as a choice of edge(s). Flat directions are just the edge in that direction, and diagonal directions are the pair of edges which make up that direction. So
```
     direction | edge(s)
   -------------------------
        flat 0 | 0
        flat 1 | 1
        flat 2 | 2
        flat 3 | 3
    diagonal 0 | 0, 3
    diagonal 1 | 0, 1
    diagonal 2 | 1, 2
    diagonal 3 | 2, 3
```

Executing a step in a direction is much easier to understand if we just draw the relevant picture. Take the tile you are on, draw any adjacent tiles (there are at most 8 of these), and then do that step. For example, with [this](###Example-Board) board, suppose we are on tile 2. Draw the board with respect to tile 2, meaning orient tile 2 canonically (0 at top, increasing clockwise) and then fill in the rest of the board:
```
        o-------o-------o
        |   0   |   0   |
        |3  2  1|1  0  3|
        |   2   |   2   |
        o-------o-------o
        |   0   |   1   |
        |1  3  3|2  1  0|
        |   2   |   3   |
        o-------o-------o
```

The only directions out of tile 2 which lead anywhere are right, down, and down-right. In numbers those are flat 1, flat 2, and diagonal 2. Let's see the result of each of these moves.

Moving right, or flat 1, out of tile 2 leaves us in tile 0. But which direction are we now? We are still pointing right with respect to tile 2, but how about with respect to tile 0? We are pointing towards edge 3, so we are now facing left (wrt tile 0). That is, starting at tile 2 direction flat 1, the next step is tile 0 direction flat 3.

Starting in tile 2 facing down, or direction 2, moves us to tile 3 facing edge 2. So we end up in tile 3 direction flat 2, or down with respect to tile 3.

The diagonal one is similar. Starting in tile 2 facing diagonal 2, or down-right, we end in tile 1 pointing diagonal between edges 0 and 3. That is diagonal direction 0, or top-left, with respect to tile 1.

## Example Streak

What if we take a single tile
```
          o---0---o
          |       |
          3   X   1
          |       |
          o---2---o
```
and glue edges 1 and 2 unflipped? Then we end up with this picture:
```
        o-------o-------o
        |   0   |   3   |
        |3  1  1|2  1  0|
        |   2   |   1   |
        o-------o-------o
        |   1   |   2   |
        |0  1  2|1  1  3|
        |   3   |   0   |
        o-------o-------o
```

The top left tile is our starting tile oriented standard. The tile on the top right is glued to it via a 1-2 unflipped edge, as is the tile on the bottom left. The bottom right tile is drawn so that it is glued to both the top right and bottom left, and both gluings are done via a 1-2 unflipped attachment. This is an accurate representation of the board.

There are 8 possible directions out of tile 1. Several are terminal. That's not a problem, it just means the streak ends there. Going in directions flat 0, flat 3, diagonal 0, diagonal 1, or diagonal 3 are terminal. If you look at the top left tile, it's obvious we can't move up, left, or any diagonal involving up or left.

How do we move right, though? That's direction 1. Look at the top left tile, go direction 1 (into the top right), and you will be facing edge 0. So moving right from tile 1 to tile 1 leaves you in tile 1 facing up. No problem, though, since the story is the same no matter which version of tile 1 you start in. You always leave from edge 1 and enter from edge 2, so you are facing edge 0 or up. Likewise going down, or direction 2, results in facing edge 3, left.

There's only one direction left to consider: down-right. According to the picture we would end up in tile 1 facing edges 0 and 3, which is direction 0 or top-left.

No matter which direction we move we either stop or can only go one further. The maximum streak in this board is 2.

## Breaking Continuity

What if we have this board:

```
        o-------o-------o
        |   0   |   0   |
        |3  0  1|3  1  1|
        |   2   |   2   |
        o-------o-------o
        |   0   |
        |3  2  1|
        |   2   |
        o-------o
```

It is not possible to glue together tile 1 edge 2 and tile 2 edge 1. Doing so would break the grid structure. Look at the central corner, the one which touches all 3 tiles. Right now it is touching 3 tiles and has 1 empty space. If we do the gluing just mentioned, there will no longer be any empty space. A corner in a grid can't have 3 tiles and no empty space, that's not a grid.

If that doesn't convince you, consider what moving down-right out of tile 0 would look like. Before the gluing, this is terminal. No problem. But after the gluing, what happens? If we move first right (into tile 1) then down (across the glue), we end up in tile 2. But if we instead move first down (into tile 2) then right (across the glue), we end up in tile 1. Moving down-right should place us in a single tile, not two different tiles! That glue is not allowed.