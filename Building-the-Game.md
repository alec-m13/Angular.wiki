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