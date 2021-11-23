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

I spent a few days figuring out what I want the game app to actually do. I came up with a definition of discretized manifold for this, described on my [other repo](https://github.com/alec-m13-Tic-Tac-Toe-pology). That has the theoretical structure of the game, this app will be an implementation of it.

I was making fine progress until I got to rendering. I have chosen to keep all the logic and data involved in the game in pure js objects and interfaces so that I can focus on the abstract there and then describe HTML rendering and all that elsewhere. As I understand it this separation of presentation and content is always good. That worked fine when the Angular component could pull its data directly from the objects, but now it is a little more complicated.

Specifically I have something called a `Grid Region` which has a `Map<[number, number], TileView | null>`. This holds either tile views or empty spaces, indexed by [x,y] plane coordinates. Every region will be centered at the origin [0,0] with positions based off that. Rendering it consists of providing a `(TileView | null)[][]` matrix oriented HTML style, with the first coordinate pointing vertically down and the second coordinate pointing horizontally right. There's a function `render()` on the `Grid Region` which finds the smallest rectangle which fits all the coordinates used in its map, generates a matrix of that size filled with nulls, and then populates the matrix with the corresponding TileViews from the map. This part is all fine.

The problem arises because I want the angular `Grid Region component` to store the `Grid Region` object, not the direct rendering. Basically I want the component's template to look like this:

```
<table>
  <tr *ngFor="let row of region.render()">
    <td *ngFor="let view of row">
      <app-tile-view *ngIf="view" [view]=view"></app-tile-view">
    </td>
  </tr>
</table>
```

This works beautifully until I change the region. Grid Regions have `set` and `erase` functions which modify the underlying map, and doing this changes the rendered table. So I need to figure out how to tell the component to watch for changes like that. This has proven to be a hurdle which has resulted in much reading of documentation and watching tutorials. I know this type of thing will be easy in the end, after all isn't this sort of the point of Angular? I'm finding the resources I'm reading to be either too simplistic to handle this or too opaque to describe what is happening, but I guess that's just how references go. I'll record my solution here when I find it.

I found a very helpful question on [stack exchange](https://stackoverflow.com/questions/46330070/angular-4-how-to-watch-an-object-for-changes) which basically says this isn't how Angular works. That's not surprising, since watching changes to an object is practically magic and Angular isn't magic. I could figure out how to hook into the change detection process and get it to work that way. I could also just modify the setter and eraser to notify the components of the change. Both of those feel like poor choices. I'm going to try redesigning away from the object-interface structure which I know and love and towards the Angular structure which I am trying to learn. Maybe I can get this to work with components instead of interfaced objects. It won't be as good of a product in my opinion, since it won't be built in a way useful outside of Angular too, but I'm trying to learn Angular here, not write a topological board game API. That can come later. Besides, why can't I just implement the interfaces directly on the component classes? That seems like a good compromise if it works. Keep the fun abstract structure of interfaces, build directly into Angular-language, and make it easy to strip Angular away if necessary in the future.