I spent a whole day trying to build the game but getting nowhere. I was just not quite getting the way objects fit into the Angular flow. Here's how I will build the tiles:

Start with an interface `Tile`. This declares the shape of a Tile object like so:
```
interface Tile {
  id: number,
  player: number,
  edges: (Edge | null)[]
}
```

Now that we know what Tile objects look like, make the Tile component. Angular sets up the files for this. In the script, give a property `@Input() tile: Tile;`. This forces each tile component to have a tile object. For some reason I can't actually force this, so I have `@Input() tile!: Tile` but I don't like it. Oh well. I filled out the HTML template using stuff like `{{ tile.id }}` to reference data from the tile.

The part I wasn't getting earlier was how to instantiate this component. In a higher component (i.e. the board) template, the element
```
<app-tile *ngFor="let tile of tiles" [tile]="tile"></app-tile>
```
iterates over the Tile object array `tiles` and draws a separate instance of the component for each, feeding the tile in with the `[tile]="tile"` assignment. This little piece took a lot of searching to find and is very good to know. Now I can finally build the game.

Here's the structure I'm going with: the Tile has an id, a player, and some edges. The edges each have a face (the tile), an edge (their index on the face), and an optional link (another edge) and flipped (boolean). A TileView is a tile along with display data consisting of which side (0-3) is up and whether the tile is oriented correctly or flipped. Flipping is done via the vertical axis when side up is actually up. TileViews can shift which consists of giving a direction to shift. The result will be the adjacent tile in that direction, where the direction is given relative to standard (0=up, 1=right). It was a lot of finnicking around with rotations and flips to get this to work. Ultimately I just brute forced by hand the transformation values, writing every possible input and output in a table and then reverse engineering a formula to match it. These are the magic formulas in the code.

I decided to break a major piece off: considering diagonals was making it much more complicated. It will be easier if I just ignore diagonals until later. Then I can bring them in in a way which can be easily generalized to other compound moves like the knight's move in chess. I'm thinking of coming up with some kind of definition for locally simply connected with respect to a move where a move is given in a format including a chunk of board. But that's for later. For now I just want to build the pure 4-directional material.

I really want to make this generalized beyond squares since the theory here applies equally well to any regular polygon. But rendering anything besides squares would require more custom graphics than I want to design. Squares are super nice because I can just render them in an HTML table element and let the browser do the actual rendering. So I'm sticking with squares for this build. Later I'll probably rewrite the magic formulas and get the game to generate them, allowing for generalization to other polygons in the process.

So now I am writing a pure 4-directional tile gluing engine. Rendering the board is like constructing an exponential map. Choose a center tile view and coordinates for that center. Then begin this iterative process where the first active piece is the center: put the active pieces into the board via their coordinates. For each one, go in the 4 directions. One one hand this gives 4 points in the rendered board, and on the other hand it gives 4 tile views. If those coordinates are available in the board, add that piece to the next iteration's active pieces. If those coordinates are already taken, mark that that direction out of that tile gave a conflict by drawing a cut line. Repeat until either the rendered board is filled or the tiles have gotten radius away from the start, where radius is a given numeric parameter.