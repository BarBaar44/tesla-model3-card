# Tesla Model 3 Card: notes for working on this repo

HACS dashboard card (Lovelace) for the owner's Tesla Model 3 ("Calimero"). Owner: BarBaar44 (Bb). Sister repos with the same conventions: [appliance-card](https://github.com/BarBaar44/appliance-card) (the reference), [vacuum-card](https://github.com/BarBaar44/vacuum-card), [room-card](https://github.com/BarBaar44/room-card) and [Heating-Control-Card](https://github.com/BarBaar44/Heating-Control-Card).

## Files

| File | Purpose |
|---|---|
| `tesla-model3-card.js` | The whole card: plain custom element, no build step, no dependencies. `TESLA_DEFAULTS` holds the owner's entities, picture and its wheel positions, `TESLA_COLORS` the colours. |
| `tests/tesla-model3-card.test.js` | jsdom tests: text, battery colours and tick, lock, sentry, charging and update badges, driving, wheel placement, editor round trips, config errors, re-render, actions. `npm test`. |
| `hacs.json` | HACS manifest (HA 2024.11+). |
| `README.md` | User docs, also the HACS info page. Keep the entity and colour tables in sync with the code. |
| `CHANGELOG.md` | One `## vX.Y.Z` section per release; the Release workflow uses it as the release notes. |
| `shot.png`, `animation.gif` | README images, linked by absolute raw URL so they render in HACS. |
| `tesla.yaml` | Minimal and full example configs. |

## Rules to keep

* Size: 6 columns by 2 rows (about 120px high, 176px wide on a phone, 256px on a desktop), next to Mushroom vertical cards. Same background and rounding (plain `ha-card`), Mushroom type: 14px / 500 primary, 12px secondary in `--secondary-text-color`.
* Nothing may overlap or run off the card at phone width. After any layout change, render it in a real browser (Playwright) in a 12-column, 56px-row grid at 360px and 520px section width, and check every element against the card edge.
* Every `ha-icon` gets an explicit size (the owner's earlier button-card attempt had an `ha-icon` stretch over the whole card).
* The lock and badges sit next to the name, not in the corners: in the corners they overlap the car. Name line on a phone, worst case (lock, sentry, charging pill "1:20", update): 4px to spare. That is why the battery % moved to the end of the bar in 0.3.0. Do not add anything to the name line without moving something else.
* Badges since 0.3.0: sentry (`switch`, on red / off grey), charging pill with time to full (only while `charging` is `charging`), update (`update` entity `on`). They replace the 0.1/0.2 template badge sensors; `badge_icon` and `badge_color` in old configs are ignored with a console warning, not an error.
* Driving: the wheels spin and the body bobs (no drive-off loop since 0.2.0). The wheels are part of the picture: `_placeWheels` lays a round crop of the picture over each wheel, squashed by k = rx/ry into the wheel's oval, with the picture inside stretched by 1/k, so at rest it matches pixel for pixel (checked with a screenshot diff). The picture faces left, so the wheels turn counter-clockwise. Default `wheels` only apply to `teslam3.png`; measured from the PNG (hub centroid, white rim ring), radius just inside the tyre.
* Paint since 0.4.0: `colors.car` (a `TESLA_PAINTS` name or any colour) is a `.paint` layer multiplied over the picture with a light-from-above gradient, masked to the picture minus the wheel ovals and the tyre bottoms. `mask-composite` needs one operator per layer (a short list repeats and subtracts every other wheel). Black is a dark grey on purpose: the drawing's lines are black. `colors.rims` (`TESLA_RIMS` or any colour) is a multiplied `.tint` inside each wheel crop; with rims set the crops also show when parked. Both only make sense on the default line drawing.
* Visual editor (`TeslaModel3CardEditor`, on `ha-form`): entity fields show the defaults; a cleared field is written as `null`, a default value is not written at all, unknown keys are kept. Keep `TESLA_ENTITY_FIELDS` in sync with `TESLA_DEFAULTS.entities`.
* Arrival since 0.5.0: `arrival` (timestamp, or a number in min/h/s) replaces the range with a flag and the time via the `arriving` class; hidden when unknown or past. One `setTimeout` to just after the arrival time re-runs `_update`, cleared on every update and in `disconnectedCallback`. That timer is the only re-render not caused by an entity change.
* The status sensor can carry whitespace: always trim.
* Tap and hold go through `hass-action` (HA's own handler). The card never calls services.
* Re-render only when one of the card's own entities changes; the DOM is built once per config and updated in place. All animations stop under `prefers-reduced-motion`.
* Top-level names are prefixed `TESLA_`/`tesla`: the file may be loaded as a classic script next to the sister cards.

## Releasing

1. Bump `VERSION`, add the CHANGELOG section, commit, push to `main`, check Validate is green.
2. The owner pushes the `vX.Y.Z` tag. **Never tag or release without the owner's explicit go.** Claude sessions here cannot push tags or create releases anyway.
3. Changes marked "no release yet" go to `main` without a version bump.
