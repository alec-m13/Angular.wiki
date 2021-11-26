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

I found a very helpful question on [stack exchange](https://stackoverflow.com/questions/46330070/angular-4-how-to-watch-an-object-for-changes) which basically says this isn't how Angular works. That's not surprising, since watching changes to an object is practically magic and Angular isn't magic. I could figure out how to hook into the change detection process and get it to work that way. I could also just modify the setter and eraser to notify the components of the change. Both of those feel like poor choices. Maybe I could try using a service and the service can deal with refresh pushes. That seems like a better choice, though I still don't really understand the point of a service. All the reference docs I've read just say "they're for anything."

Ok after a little more reading and watching tutorials I have been convinced that there should be no function calls in the template, at least not like what I want to do. Instead I'll just keep the same structure I had originally and have a property `rendered` on `Grid Region` which the region itself will keep updated. Then the template can just refer to that rendered property and all will be well.

_____________________

I have spent a few days working out rendering the regions. I tried to keep it general to really hammer out the structure and utilize types and all that and it has gone well. One caveat was that sets and maps use object reference instead of value equivalence, so this:
```
let set = new Set<[number]>();
set.add([0,0]);
set.has([0,0]) // this is false

let a = [0,0];
set.add(a);
set.has(a) // this is true
```

All the coordinates are [number, number] pairs so this was a design-breaking issue until I came up with a solution. I created a unification scheme which is basically an identity function but with changing the object reference. The idea is to plug in a coordinate pair and it will look if that pair has been encountered before. If so it will return the object reference to the previously encountered coordinate pair with the same xy values, and if not it will stash that coordinate pair and return it. See a 1d version here:
```
let stash = {};
function unify(arr: [number]): [number] {
  return stash[arr[0]] || (stash[arr[0]] = arr);
}

let a = [0], b = [0];
a === b; // false
console.log(stash); // {}
a === unify(a); // true
console.log(stash); // {"0": a}, though it appears as {"0": [0]}
b === unify(b); // false
console.log(stash); // {"0": a}, unchanged
unify(a) === unify(b); // true, intended use of unify
```

That solved this particular issue.

A lot of work went into figuring out the different stages of rendering. I came up with the concept of a rendering window which is an intermediate stage between region (with arbitrary shape) and rendered object (array of tile views). The rendering window wraps around the arbitrary shape and gives it a regular shape (rectangle), filling the empty spaces with a special null tile. This required removing null from all arrays so now everything is rendered as tile views only, no null. Null tiles are tiles with negative ids and they have special css to make them invisible. This also allowed for special border styles to demarcate holes vs window fluff void. Keeping this general (wrt coordinate type and render type) was fun. I enjoy thinking abstractly.

At this point the program can render a region. Just in case I didn't say it earlier a region is a subset of the reference grid (concretely a subset of the xy plane) filled with tile views. It's the program version of a chart, sort of a map from the board to the reference grid. They render now so it is much, much easier to visualize what is happening. I'll add a screenshot of the test region to show what I'm talking about here.

I built a pipe to see how that works. The tile view pipe takes tile view data and transforms it into the data required for CSS selectors and whatnot. The most important one is the CSS transform transformation which transforms the orientation (number) to a string which is set as the style attribute. Other pipe functionality is for marking boolean attributes like `isorigin` or `isnull` which get special CSS rules. The pipes worked out great and they are very useful, it felt awkward putting the CSS computations anywhere else.

_______________________

There are two use cases which I can see coming for regions. The main one is in the atlas: regions are the fundamental building block for those. The other is in defining moves. I want to start with the atlas since I have a better idea of what it will end up looking like, but there's an argument for starting with moves first. To keep things simple I am requiring my atlases to have a resolution which just means that all charts are defined over the same region coordinates. Resolution is the set of coordinates used in the charts. The plan is to compute the resolution after all the moves have been defined by taking the domains of definition of all the moves and unioning them into the resolution. Then it will be the smallest possible while being large enough for all moves to be unambiguously resolvable.

In choosing which to start developing first (atlases or moves) I have to decide which comes first logically. Basically, should it be possible to create new moves during the game? More accurately, should it be possible to create new moves on larger domains than the board's resolution? I think the answer is obviously yes because that's cool, but with limits. Boards (atlases) should be able to answer the question `can you increase your resolution to this shape?" and if that answer is yes then they should increase their resolution and then moves can be defined on that larger resolution. If the board is too topological to expand the resolution then it's fine for the board to reject that offer. The end user will have to alter the board with topological changes to make it able to handle the bigger moves. I'll start with atlases and resolutions. Then I'll make a resolution increasing process, then moves, then the games will be much closer to being ready to play.