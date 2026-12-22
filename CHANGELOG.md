# Changelog

All notable changes to The Knowledge Press: The Disulfides are recorded
here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.3] - 2026-12-22

### Added

- **A Flux-Frontiers fleet mark.** The arch from The Disulfides' own logo,
  Ca-Cb-S-S-Cb-Ca on one arc with the two sulfurs lettered S, redrawn in
  the fleet's Art Techno style, with the tagline FAMILIES . CLASSES .
  BONDS. It names the project wherever the fleet's other marks appear; the
  logo and favicon are unchanged. `scripts/build_logo.py` draws the mark, a
  64 px icon and a banner as SVG under `assets/` and writes the PNGs.

### Security

- **vite 8.3.7** (was 8.3.6) for a critical advisory against 8.3.0-8.3.6:
  anyone on the network could run code on a computer with the dev server
  open to it, as `npm run dev` did until now. The floor in
  `web/package.json` is now `^8.3.7`. Run `npm ci` in `web/` in every
  checkout. The built site is not affected.
- **The web dev server answers this computer only.** `npm run dev` and
  `make web-dev` no longer listen on the network. To try the orchard on a
  phone or iPad, use `npm run dev:lan` or `make web-dev-lan`.

## [0.2.2] - 2026-11-08

### Changed

- The web lock is refreshed to the newest versions the existing ranges
  allow (React 19.2.9, three 0.186.1, Vite 8.3.6, zustand 5.1.0, Tailwind
  4.3.5). No floor changed.

### Fixed

- **The ring tour leaves a grove at a drive.** Started from a tree, the
  guided tour crawled toward the ring, held to the slow pace meant for
  drifting off the road, and then braked in the middle of the grove to face
  the grove's sign from well off the road. It now drives to the ring at full
  tour speed, skips the stop for the grove it set out from, and pulls up at
  the next grove on the road. Ported from The Forest (knowledge_press #82).

## [0.2.1] - 2026-10-29

### Added

- A logo, `logo.svg`, in the README: a class tree inside the orchard's
  ring roads, its leaves tinted by energy, and a disulfide under the
  title.

## [0.2.0] - 2026-10-28

### Added

- The orchard on GitHub Pages, https://flux-frontiers.github.io/kpress_disulfide/,
  built and deployed from `main`. Its databases and the Spirits' models
  come from the draft `web-data` release; `make web-data-publish` uploads
  them and redeploys.
- Badges for the disulfide and structure counts, 158,965 and 35,367.
- A user guide, https://flux-frontiers.github.io/kpress_disulfide/docs/:
  `docs/` and `mkdocs.yml`, rendered by mkdocs-material into `web/dist/docs`
  by the Web workflow and published beside the orchard; `make docs-install`,
  `make docs` and `make docs-serve` build it locally. The About dialog links
  to it.

### Changed

- Eureka's plaque: she is pulling the idea from her mind and her heart,
  and joining the two halves of the chip is the symbolic act.
- Schematic mode's member beads are dodecahedra, 36 triangles in place of
  a 352-triangle sphere: on Ultra, with shadows on, the frame peaks
  around 1M triangles in place of 9.8M.

### Removed

- The subset database from the app and the site: `make forest` and
  `make demos` export only the full database. The subset stays as the
  test fixture.

## [0.1.0] - 2026-10-26

### Added

- The web orchard, read from `proteusPy.export_web` databases in
  `web/public/forests/`: the subset (4,575 bonds) or the full database
  (158,965 bonds, the published set within proteusPy's Ca and Sg
  cutoffs), chosen on the start screen.
- One tree per binary class (32): its quadrant classes the first ring of
  limbs, its octant classes and folded `-other` tips the second, and up to
  12 sampled bonds per octant class on a dome above it. Every class gets
  the arc it needs on its ring, crowded rings split into up to four rows, and
  limbs climb at one pitch.
- Leaves and bond beads colored by torsional energy on a fixed ramp, blue
  for relaxed to red for strained.
- One grove per class family: the six named families and each unnamed
  binary class, 18 in all: the unnamed classes on the inner ring, the
  named families on the outer, each spaced by its crowns, with a species
  per family.
  A grove is sized by its trunks, with its largest tree by the ring road
  and its crowns reaching over the road.
- Model disulfides drawn ball-and-stick with proteusPy's colors and radii:
  each grove's representative at its stop, each tree's own model at its
  foot, and the home disulfide on the hub's monument, from its real
  coordinates.
- The database tree at the hub: every bond in the trunk and the 32 binary
  classes as its limbs, in their families' colors.
- The reader: a class card (consensus torsions with spreads, energy, Cα
  distance, the model, parent and children, sampled bonds with RCSB links)
  and a bond card (PDB entry, residues and chains, resolution, torsions,
  energy, Cα and Sγ distances, its class at each tier, the bond drawn).
  "Make this the home disulfide" moves the monument.
- The lantern search over PDB ids, class ids, family names and function
  words.
- The guided tour, which visits the named families' groves first, each set
  largest first, and speaks each family's classes, bonds, function and
  energy.
- The album, with ranks on the way to a doctorate: Undergraduate,
  Research Assistant, Graduate Student, PhD Candidate and Doctor of
  Philosophy. Each class collected rides in the cart as a model of its
  disulfide, held on a brass pin over a stand in its grove's color, low
  and high in a checkerboard.
- Cameras in the order in the cart, behind it, above it, god's eye. The
  view above the cart looks down on the collection, which fills the bed
  from the front.
- Defaults: behind the cart, Medium bonds, sparse octants pruned and
  random weather on.
- Schematic mode (V): binary and quadrant classes as cubes and octant
  classes as octahedra, colored by tier, bonds as spheres colored by
  energy, on straight brushed-aluminum limbs.
- R and F raise and lower the view, up to 60 m.
- T, or "Whole tree" on a tree's card, looks down on the nearest tree whole;
  T again or driving comes back.
- The cart cruises faster out on the rings, up to 2.2 times, so a lap of
  any ring takes about as long as the inner one.
- The hub plaque opens to read in a panel, from its lectern or the hub
  card.
- Name plates (N), off by default: shown only near a tree and laid out so
  none covers another.
- `web/LAYOUT.md`, describing how the orchard represents the database.
- The Spirit of Life from Art Techno, 10 m tall in her own exhibit glade
  beside the Double Helix, floodlit at night; `make art` copies her
  models (CC BY-NC 4.0, not committed).
- Art Techno's Spirit of Innovation, Eureka, 10 m tall in a third
  exhibit glade, by the same treatment.
- Bond complexity in settings: 1, 3, 6 or every sampled bond per octant
  class, without moving a class; the home disulfide always shows.
- Prune sparse octants in settings: only the octant classes with their own
  limb are drawn, and the folded `-other` tips and any quadrant left with
  nothing else are left as gaps, without moving a class or a tree.
- A click on a limb of the database tree takes the cart to that binary
  class's tree.
- A free look: drag or the arrows turn and tilt the view, straight up and
  down included, and it stays where it is left; Look ahead (X, or the
  target button) brings it back. Home, any jump, a change of view and
  riding the ring all reset the look and the R/F height.
- On a touch screen, buttons to raise and lower the view.
- An exhibit opens its plaque when clicked, as its plaque does.
- The home disulfide stands on a brass pin over its plinth, lit from above
  and ringed by floor lights.

### Changed

- Started as a copy of The Knowledge Press: The Family at `22699d8`; see
  `PROVENANCE.md`. The sky, weather, roads, cart, Double Helix and tour
  come from there unchanged; the Mysterium Cosmographicum and the
  armillary sundial were not kept.
- The start screen offers the full database first.
- The Spirits are drawn from simplified copies until the cart is within
  30 m, and a full model is held only within 60 to 90 m of its glade, so
  the orchard holds about 84 MB of textures away from them, not 243 MB.
- Leaner fir, pine and oak leaves: on Ultra a god's-eye frame drops from
  9.9M to 5.9M triangles, shadows still on.
