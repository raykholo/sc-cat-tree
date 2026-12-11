# Cat Tree

A cat tree: a square base, a sisal post, a chamfered cube with a doorway, and a perch on top. Every face of the cube carries its view name in large dark letters (FRONT, BACK, LEFT, RIGHT, TOP, BOTTOM), so it works as a view navigator: click a face and SolidCraft looks straight at it.

![Cat Tree](docs/iso.png)

## Use it as your view navigator

Open the design, then right-click the view navigator (or Preferences > Navigation > View navigator) > Custom, pick the body, and choose Modeled texture for its colours.

![Cat Tree as the view navigator](docs/navigator.png)

The body to pick is `CatTree`. A custom navigator takes one body under 10,000 triangles, and its thinnest width must be at least a fifth of its widest. `CatTree` is one body of 8,346 triangles at the normal display quality, and about 1.6 times as wide as it is thin, so it is accepted.

## Files

- `cat-tree.sc`: the design (one body, `CatTree`; the perch top is 60 mm above the base).

## Licence

MIT or Apache-2.0, at your option. See `LICENSE` and `LICENSE-APACHE`.
