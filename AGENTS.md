# EmDash Randomizer

## Set up and run

With Node 24, run `npm ci` and `npm test`. The [cached catalog test](test/randomizer.test.mjs) expects a 302 redirect, then a 404 after the only post becomes a draft. Tests exit automatically. No site or credentials needed.

## Development

See [product requirements](docs/PRD.md) and [design](docs/DESIGN.md).

Run `npm test`, `npm run build` and `npm run validate` after plugin changes. Preserve publication and taxonomy checks on cached picks. Keep the MIT notice in [README](README.md). The registry bundle omits LICENSE.
