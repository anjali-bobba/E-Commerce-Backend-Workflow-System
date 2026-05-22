# TODO - Fix errors and provide output

## Plan recap
- Identify why `npm start`/`node server.js` can’t locate `server.js`.
- Check directory assumptions: repo root vs `ecommerce-backend/`.
- Fix package.json scripts so `npm start` runs the correct server file.
- Run `npm start` from the correct location and verify output.

## Steps
- [ ] Inspect root `package.json` scripts and verify entry paths.
- [ ] Inspect `ecommerce-backend/package.json` scripts and verify entry paths.
- [ ] Update scripts (likely in root `package.json`) to point to `ecommerce-backend/server.js`.
- [ ] Re-run `npm start` and confirm server boots.
- [ ] (If still failing) run `node ecommerce-backend/server.js` and resolve any runtime issues.

