# Alpinions — Italy 2027

A visual comparison of OLM Nature Escape, AMA Stay, Hotel Waldrast, and My Arbor for February 14–19, 2027. Includes property and room galleries, organizer-supplied quotes, a comparison table, and a ski map for Kronplatz, Sellaronda, Alta Badia and Cortina.

## Deploy to Cloudflare Workers

The site is buildless HTML, CSS and JavaScript. Deploy the `dist/` assets with the included `wrangler.jsonc`.

1. Connect this repository to your Worker in Cloudflare's Builds settings.
2. Select production branch `main` and the repository root.
3. Leave the build command empty and use `npx wrangler deploy` as the deploy command.
4. Ensure `name` in `wrangler.jsonc` matches the existing Worker name. The package currently preserves `andiamo-italy-2027`; update it if your Worker is named differently.
5. Keep `alpinions.com` attached to that Worker as a custom domain.

After the Git connection is configured, pushes to `main` trigger deployments. This repository alone does not configure that connection or change DNS.

For a manual deployment, run `npx wrangler login` followed by `npx wrangler deploy`.

## Editing

- `dist/data.js`: hotel information, quotes, room selections, gallery entries.
- `dist/app.js`: shortlist, comparison, galleries and local voting.
- `dist/map.js`: hotel locations, ski map controls and official map links.
- `dist/styles.css`: responsive layout and visual styling.
- `dist/assets/`: bundled photographs, fonts and graphics.

Run `node --check dist/app.js`, `node --check dist/map.js`, and `node --check dist/data.js` after JavaScript edits. Preview `dist/` with a local static server.

## Current limitations

Votes and trip edits are saved only in each browser's localStorage. There is no shared vote tally or cross-device synchronization yet. Quotes are for the specified five-night booking and do not recalculate with date changes. Waldrast's room configuration remains undecided. OLM XL and Nest Suite use the limited verified category-photo collections plus floorplans.

Map tiles require internet access. OpenStreetMap and OpenSnowMap provide geographic and piste/lift data, with attribution in the map. The map does not provide live piste opening status or driving directions. Official resort maps are linked for reference.

## Sources and licenses

`PHOTO_SOURCES.json` records original official hotel photo URLs and provenance; photographs remain credited to their respective owners. `MAP_SOURCES.json` records map-coordinate and ski-area sources. Bundled Leaflet has its license in `dist/vendor/leaflet-LICENSE.txt`. Font licenses are included with the font assets.
