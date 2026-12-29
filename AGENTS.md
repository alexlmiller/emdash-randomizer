# emdash-randomizer

## Set up and run

Use Node 24 and `npm ci`. Run `npm test`, `npm run build`, then `npm run validate`. The [fixture tests](test/randomizer.test.mjs) check that cached picks still respect publication status and taxonomy. Commands exit on completion. The plugin needs an EmDash site for a live route.

## Development

Run the fixture and registry checks above after any route or manifest change. Preserve the plugin license.
