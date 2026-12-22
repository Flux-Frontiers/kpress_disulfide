# Release Notes -- v0.2.3

> Released: 2026-12-22

A security update for anyone who runs The Disulfides from a checkout. The
orchard itself looks and drives as before. It is published at
https://flux-frontiers.github.io/kpress_disulfide/ and its user guide at
https://flux-frontiers.github.io/kpress_disulfide/docs/.

## What changed

**A security update for developers.** Vite is now 8.3.7. Versions 8.3.0 to
8.3.6 let anyone who could reach the dev server run code on the computer
running it. The published orchard was not affected.

**The dev server stays on your computer.** `npm run dev` and `make web-dev`
used to answer the whole network, and now answer only the computer they run
on. To try the orchard on a phone or iPad, use `npm run dev:lan` or
`make web-dev-lan`.

**A project mark.** The Disulfides has a mark, an icon and a banner in the
style of the other Flux-Frontiers projects. The logo is unchanged.

## Upgrading

If you run the orchard from a checkout, run `npm ci` in `web/` to get the
Vite fix. The web data is unchanged.

---

_Full changelog: [CHANGELOG.md](CHANGELOG.md)_
