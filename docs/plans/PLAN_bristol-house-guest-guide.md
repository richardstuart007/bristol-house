# PLAN_bristol-house-guest-guide — bristol-house

## Title
Bristol House guest guide — floor plan + guest info as a Next.js web page

## Context

**Goal:** a single mobile-friendly web page for guests of the Bristol House flat — a
simplified, to-scale floor plan plus all practical guest information — built as a Next.js
app in this project, deployed to a public URL (hosting/domain decided before launch), with
a printable QR code for the flat.

**Locked decisions (from discussion 2026-09-06):**
- **Delivery:** a Next.js app in the `bristol-house` repo (not a Claude Artifact).
- **Project shell is the user's job:** the user hand-copies `package.json` and configs
  from an existing project, decides on `nextjs-shared` (or not), and runs `npm install`.
  Claude starts only once the scaffold is in place, and never runs installs.
- **nextjs-shared + DB stack: KEPT** (user decision 2026-09-06 — "it will be useful", "I
  am sure there will be a database"). `nextjs-shared`, `pg`, `@neondatabase/serverless`,
  `@types/pg`, `dotenv`, `tsx`, `@heroicons/react` and `scripts/schema.sql` all stay. A
  database is expected in future (e.g. DB-backed editable guest info + an admin area).
  **v1 scope is unchanged:** the guest-guide content is still a plain content module, not
  DB-backed yet — the stack is installed and ready, used later.
- **Hosting / domain:** decided later, before launch. QR code points at the eventual
  deployed URL.
- **Floor plan source:** an **SVG** the user's friend produces, saved at
  `docs/floorplan/floorplan.svg`. It is a **simple guest outline, not an architectural
  drawing** — room shapes + room names (as real `<text>`), doors/openings marked simply,
  rough proportions only. **No true scale, no scale bar, no dimensions, no wall
  thicknesses.** Claude restyles it for the guest theme; the SVG's own `viewBox` is the
  coordinate space plan-point positions are stored against. Nice-to-have: each room in its
  own `<g id>`.
- **All guest information is public and on the page**, including key-safe / door-entry /
  alarm codes. Exposure risk (a public URL, no password) was flagged and accepted by the
  user — it is their property and their call.
- **Interactive:** static v1 (labelled plan + text sections). Tap-a-room hotspots are
  deferred — decide after the user sees v1; adding them later is a small change.
- **Extras:** WiFi network + password in a large copy-to-clipboard block; a printable
  QR-code section pointing at the deployed URL.

**Page sections (top to bottom):**
1. Header — "Bristol House" + short welcome line
2. Floor plan — simple guest outline (room shapes + names, doors/openings), inline SVG,
   pinch-zoom on mobile; not architectural scale, no scale bar
3. Getting here — directions from Temple Meads / airport / by car; which door + which
   floor; parking (zone / permit / nearest car park); bin store location + collection day
4. Entry & keys — key-safe location + code, door-entry code, alarm code + procedure,
   where keys go
5. WiFi — network name + password, large copy-to-clipboard block
6. Heating, hot water & appliances — thermostat, boiler, hob/oven, washing machine,
   dishwasher, TV
7. Check-out — time, keys, rubbish, dishwasher, windows, heating
8. House rules — smoking, pets, parties, quiet hours, max occupancy
9. Emergencies & shut-offs — host number, building manager, water stopcock, fuse box,
   gas shut-off, nearest pharmacy / A&E (Bristol Royal Infirmary); shut-off locations
   also pinned on the floor plan
10. Local recommendations — optional
11. Host contact

**Scaffold cleanup (project copied from `infostore` 2026-09-06):**
The shell is a full copy of infostore. `nextjs-shared` + the DB stack are KEPT (see above),
so cleanup is limited to infostore's own feature code:
- **Delete:** `src/app/dashboard/` (infostore "entries" feature — imports non-existent
  `@/src/lib/entries`, won't compile), `lib/` (empty top-level), `tsconfig.tsbuildinfo`
  (stale build cache, regenerated). Fresh admin UI is built later once the DB schema exists.
- **Keep:** `src/app/owner/` (nextjs-shared dev admin panels — logging/cache/session-storage;
  standard shared tooling for a DB project), all DB deps, `next.config.mjs`,
  `src/app/globals.css`, `tailwind.config.ts`, `tsconfig.json`, `postcss.config.mjs`,
  `.npmrc`, `.gitignore`, `next-env.d.ts`, `scripts/schema.sql` (empty until tables designed).
- **Fix:** `package.json` `name` typo `bristol-hoouse` → `bristol-house` (user's file — fix
  before `npm install`).
- **Rewrite during content build:**
  - `src/app/page.tsx` — InfoStore welcome → guest guide.
  - `src/app/layout.tsx` — InfoStore metadata → Bristol House; keep `DevLayoutHeader` +
    `POSTGRES_DATABASE_LOCATION` (DB is coming) and the Geist font + globals shell.
  - `.env` / `.env.locallocal` / `.env.localprod` — currently point at infostore's databases
    (`infostore` / `infostore_prod`; credentials and admin path redacted, see the env files). Repoint
    to bristol-house's own database name/credentials once the user has created it.

**Inputs required before the content build can start:**
- [ ] Scaffolded Next.js project in place — `package.json`, configs, folder structure,
      `node_modules` installed (done by the user)
- [ ] AutoCAD floor plan export (SVG preferred, DXF backup) placed in the `bristol-house`
      folder — one flat, one floor, one sheet; room names as text labels; at least one
      known real dimension or a stated scale; real-world units (mm)
- [ ] Photos of the flat — for **content only** (what is in each room; where the
      thermostat, fuse box, water stopcock, gas shut-off and bins are), not for geometry
- [ ] Completed guest-info checklist (Claude supplies it) covering every page section above

## Plan
- [x] Claude produces the guest-info checklist (one fill-in item per page section) — `docs/guest-info-checklist.md`
- [x] Fix package.json `name` typo (`bristol-hoouse` → `bristol-house`) — done by Claude (user delegated the reinstall)
- [x] Delete infostore feature cruft: src/app/dashboard/, lib/, tsconfig.tsbuildinfo
- [x] Rewrite src/app/layout.tsx for Bristol House (metadata only; DevLayoutHeader + POSTGRES_DATABASE_LOCATION kept)
- [x] Install deps — plain `npm install --legacy-peer-deps` (user chose this over full #reinstall to skip the DB-dependent build step); `npx tsc --noEmit` passes clean
- [x] `.env.locallocal` repointed at `local_bristol-house` + PORT 4090 (done by user); package.json ports set to 4090/4092
- [x] `xlg_logging` created in `local_bristol-house` (done by user); `scripts/schema.sql` populated with the current nextjs-shared definition
- [ ] `.env` still holds infostore values — user runs `npm run locallocal` to activate the new config
- [ ] `.env.localprod` — deferred; prod DB not created yet ("not ready for that")
- [ ] User provides the AutoCAD floor plan export (SVG preferred, DXF backup) into the bristol-house folder
- [ ] User provides flat photos (content only — thermostat, fuse box, stopcock, gas shut-off, bins, room contents)
- [ ] User returns the completed guest-info checklist
- [ ] Verify inputs before building: scaffold runs, floor plan export is readable with room labels and a usable scale reference, checklist covers all sections
### Skeleton (built 2026-09-06) — REVERTED same day
Built a custom skeleton (`src/lib/guestGuide.ts` + `constants.ts`, `src/ui/Section|Field|
WifiBlock|FloorPlan|QrSection.tsx`, a full `GuestGuidePage`). User then directed: "ignore the
CAD for now, just an empty page with a title and an owner route with logging; use shared
components, do not create your own." All of it removed — see "Reset to minimal" below.

### Reset to minimal (user direction 2026-09-06)
- [x] Deleted all 7 custom skeleton files (`src/ui/Section|Field|WifiBlock|FloorPlan|QrSection.tsx`, `src/lib/guestGuide.ts`, `src/lib/constants.ts`)
- [x] `src/app/page.tsx` — minimal `HomePage`, just `<h1>Bristol House</h1>` in a `max-w-2xl` container
- [x] `src/app/layout.tsx` — reverted the `dark:` body classes back to the infostore baseline (`bg-white text-gray-900`)
- [x] `src/app/owner/page.tsx` — added `persistKey='owner-main'` (CONSUMING_PROJECTS.md §8); tabs unchanged (Logging / Cache / Session Storage), all shared components
- [x] Deleted non-standard owner sub-routes: `src/app/owner/cache/` (hand-written `layout.tsx` — §8 says never write a custom owner layout; plus an orphan nested `/owner/cache/cache` route) and `src/app/owner/logging/` (orphan standalone route; Logging is already a tab)
- [x] Read `node_modules/nextjs-shared/CONSUMING_PROJECTS.md` §7 (UI components) + §8 (Owner route) — confirmed no shared page-shell/heading component exists, so the bare `<h1>` is plain markup, not a component
- [x] `npx tsc --noEmit` passes clean

### Remaining (blocked on user inputs — CAD export, photos, completed checklist)
- [ ] Rebuild the guest-guide content using nextjs-shared components only (`MyBox`, `MyLink`, `MyButton`, `MyTab`, etc. per §7) — no bespoke components
- [ ] Inline `docs/floorplan/floorplan.svg` as a guest outline — room shapes + room names + doors/openings; restyle for the guest theme; per-room `<g id>` if present. No wall-thickness / scale-bar / architectural detail.
- [ ] Emergency shut-off locations become `safety` plan points (see Phase 2), not a separate list
- [ ] Guest-info content module fed from the completed checklist
- [ ] WiFi copy-to-clipboard, printable QR section, full design pass, `npm run build` green

## Phase 2 — Areas + Items (searchable plan) — design 2026-09-06

**Locked decisions (user, 2026-09-06):**
- DB-backed now (not a TS module).
- A "show by default" flag on plan locations (key locations drawn always; the rest only
  appear when they match a search).
- Add/move/edit UI = a new tab on the existing `/owner` page.

**Model — CONFIRMED (user, 2026-09-06).** The SVG carries room outlines only. Five small
tables; adding an appliance is a form entry, never an SVG edit.

- **Room** — top level: Lounge, Bed 1, Bed 2, Hall, Bathroom, Balcony. Linked to the SVG.
- **Area** — a labelled spot **within one room**, drawn on the plan: a named place ("Airing
  cupboard", "Under stairs") *or* a generic zone ("Area A", "Area B"). Optional.
- **Item** — every placeable thing (appliance, furniture, fixture, sanitary, small item):
  in a room, optionally narrowed to an area, plus free-text position, optional map pin,
  description. The table that grows via a form.
- **Kind** — a lookup table for item kind (was going to be a hardcoded list).
- **Content** — guest-guide text sections, key/value.

### Proposed schema — CONFIRM NAMES BEFORE #code
All tables: `GENERATED BY DEFAULT AS IDENTITY` PK, no `REFERENCES`, no `CASCADE`, added to
`scripts/schema.sql`. Cross-table ids are plain integers (cf. infostore `arg_entid`). 3-char
ids checked unique vs schema (only `xlg` today).

> ⚠ **`troom_room`** (user's suggestion) has a **4-char** id `room`; the convention is 3.
> Pick: `trom_room` (`rom_*`) · `trm_room` (`rm_*`, 2-char like legacy `tse_`) · accept
> `troom_` / `room_*` as an exception.

**`troom_room`** — cols `room_*`  (seed: Lounge, Bed 1, Bed 2, Hall, Bathroom, Balcony)

| Column | Notes |
|---|---|
| `room_roomid` | IDENTITY PK |
| `room_name` | "Lounge", "Bed 1", … |
| `room_svg_id` | the `<g id>` in `floorplan.svg` |
| `room_x` / `room_y` | fallback centre point (viewBox units) |
| `room_sort` | |

**`tare_area`** — cols `are_*`

| Column | Notes |
|---|---|
| `are_areid` | IDENTITY PK |
| `are_roomid` | the room it's in (plain int) |
| `are_name` | "Airing cupboard", "Area A" |
| `are_x` / `are_y` | marker position on the plan (viewBox units) |
| `are_sort` | |

**`tknd_kind`** — cols `knd_*`  (seed: Appliance, Furniture, Fixture, Sanitary, Supply, Other)

| Column | Notes |
|---|---|
| `knd_kndid` | IDENTITY PK |
| `knd_name` | "Appliance", … |
| `knd_icon` | optional icon key |
| `knd_sort` | |

**`titm_item`** — cols `itm_*`

| Column | Notes |
|---|---|
| `itm_itmid` | IDENTITY PK |
| `itm_label` | "Dishwasher", "Hair dryer", "Fuse box" |
| `itm_kndid` | → `tknd_kind` (plain int, NOT NULL) |
| `itm_roomid` | → `troom_room` (plain int, NOT NULL) |
| `itm_areid` | → `tare_area` (plain int, NULL = whole room) |
| `itm_position` | free text — "under the counter", "top shelf" |
| `itm_x` / `itm_y` | optional precise pin (viewBox units); NULL → use the area, else the room |
| `itm_aliases` | space-separated search synonyms |
| `itm_help` | description / how-to-use |
| `itm_show_default` | boolean NOT NULL DEFAULT false — pin shown without a search? |
| `itm_sort` | |

**`tcnt_content`** — cols `cnt_*`  (or rename to `tgtx_guidetext` / `gtx_*`)

| Column | Notes |
|---|---|
| `cnt_cntid` | IDENTITY PK |
| `cnt_section` | 'gettingHere', 'wifi', 'checkOut', … |
| `cnt_key` | 'address', 'network', 'password', … |
| `cnt_label` | "Address", "Network" |
| `cnt_value` | text |
| `cnt_sort` | |
| | UNIQUE (`cnt_section`, `cnt_key`) |

### Code types (DD-faithful — global CLAUDE.md "Variable naming")
- `Room` { roomid, name, svgId, x, y, sort }  (`room_svg_id` → `svgId`; x/y `number | null`)
- `Area` { areid, roomid, name, x, y, sort }
- `Kind` { kndid, name, icon, sort }
- `Item` { itmid, label, kndid, roomid, areid, position, x, y, aliases, help, showDefault, sort }
- `Content` { cntid, section, key, label, value, sort }
- `src/lib/constants.ts` (re-created): no kind list now (it's `tknd_kind`); just the marker
  styling map keyed by `knd_name` and any tunables.

### Coordinate model
`room_x/y`, `are_x/y`, `itm_x/y` are in `floorplan.svg`'s own `viewBox` space, on a `<g>`
inside the same `<svg>` so they scale/pan with the plan. Rooms highlight via `room_svg_id`.
Admin click-to-place converts pointer → SVG coords via `svg.getScreenCTM().inverse()`.

### Guest-facing rendering
- Floor plan = one inline `<svg>` from `docs/floorplan/floorplan.svg`; an overlay `<g>` for
  area markers + item pins.
- Default view: room outlines + labels, plus area markers, plus pins for items with
  `itm_show_default = true` (fuse box, stopcock). Everything else appears on search.
- Tap a pin / matched result → `nextjs-shared/MyPopup`: item label + kind as title +
  "Kitchen › Area A — under the counter" (room › area — position) + `itm_help`. Tap-based.
- Search → highlight the room (`room_svg_id` glow) + the area marker + drop the item pin
  (at `itm_x/y`, else `are_x/y`, else `room_x/y`).

### Search
- `nextjs-shared/MyInput` above the plan.
- Case-insensitive substring over `itm_label` + `itm_aliases` **and** `are_name` **and**
  `room_name`.
- Results: "Dishwasher — Kitchen · under the counter". Select → pan/zoom + pin + `MyPopup`.
- Clear → default view.

### Admin — `/owner` tabs
- Add to `owner/page.tsx`'s `OwnerPage` tabs (CONSUMING_PROJECTS.md §8):
  `{ label: 'Plan', content: <PlanAdmin /> }` and `{ label: 'Content', content: <ContentAdmin /> }`.
- `PlanAdmin` — client, `next/dynamic({ ssr:false })` (§10). Panes:
  - **Rooms** — imported from the SVG's `<g id>`s once it lands; edit name / fallback centre.
  - **Areas** — add: name + parent room + click-the-plan for the marker point. Rare.
  - **Kinds** — a small edit-in-place list (mirror `OwnerRoutingMaintenance`).
  - **Items** — the everyday pane. Form: `nextjs-shared/MyInput` label / aliases / position,
    a kind `MySelect` (from `tknd_kind`), a room `MySelect`, an area `MySelect` (areas in the
    chosen room), `MyTextarea` help, `MyToggle` showDefault, optional "pin on plan" click →
    `itm_x/y`.
  - CRUD via `nextjs-shared` `table_fetch` / `table_fetch_join` / `table_write` /
    `table_update` / `table_delete`, `caller: 'PlanAdmin'`, `skipCache: true`.
- `ContentAdmin` — edit-in-place table over `tcnt_content` (mirror `OwnerRoutingMaintenance`).
- Guest side: a server component `table_fetch`es rooms + areas + items (+ content) cached,
  passes them to the client components.

### Relationship to the guest guide
- **Fixtures** (stopcock, fuse box, gas shut-off, alarm) → `titm_item`, kind Fixture,
  `itm_show_default = true`.
- **Appliances** (oven, hob, dishwasher, washing machine, TV, thermostat, boiler) →
  `titm_item`, kind Appliance, how-to-use in `itm_help`.
- **Sanitary ware** (bath, shower, WC, basin) → `titm_item`, kind Sanitary — only if the
  host wants them pinned.
- Pure `tcnt_content` text: Getting here, Entry & keys, WiFi, Check-out, House rules, Local
  recs, contact / emergency numbers.

### DECISIONS — all resolved (2026-09-06)
1–7. DB-backed · text in key/value `tcnt_content` · SVG = rooms/areas only · items are pins
   (no drawn shapes) · kind is a table (`tknd_kind`) · rooms seeded Lounge/Bed 1/Bed 2/Hall/
   Bathroom/Balcony · `tare_area` kept (each area in one room; named place *or* zone).
8. Room table = **`trom_room`** (`rom_*`), 3-char id `rom` (user pick).
9. Names confirmed: `tare_area` (`are_*`), `tknd_kind` (`knd_*`), `titm_item` (`itm_*`),
   `tcnt_content` (`cnt_*`).

### BUILT 2026-09-06 (SVG-independent foundation)
- [x] `scripts/schema.sql` — the 5 tables (`trom_room`, `tare_area`, `tknd_kind`,
      `titm_item`, `tcnt_content`). SQL for the user to run in pgAdmin4 is in the #code
      completion message (tables + seed rows for kinds + rooms).
- [x] `src/lib/structures.ts` — `Room` / `Area` / `Kind` / `Item` / `Content` row types
      (DD-faithful field names).
- [x] `src/lib/rooms.ts` / `areas.ts` / `kinds.ts` / `items.ts` / `content.ts` — `'use server'`
      CRUD via nextjs-shared `table_fetch` / `table_write` / `table_update` / `table_delete`,
      `caller` threaded, admin reads `skipCache: true`.
- [x] `src/lib/constants.ts` — re-created; `KIND_MARKER_STYLE` map + `GUEST_GUIDE_SITE_URL`.
- [x] `src/ui/owner/ContentAdmin.tsx` (+ `ContentAdminLoader.tsx`, `next/dynamic ssr:false`) —
      the `/owner` **Content** tab: list rows by section, edit label/value/sort in place,
      add, delete (with `MyConfirmDialog`). Fully working, no SVG needed.
- [x] `src/app/owner/page.tsx` — added **Plan** and **Content** tabs.
- [x] `src/ui/owner/PlanAdminPending.tsx` — placeholder for the **Plan** tab.
- [x] `npx tsc --noEmit` passes.

### SVG received 2026-09-06 — `docs/floorplan/floorplan.svg` (51 KB)
- `viewBox="0 0 1683.6 2383.92"` (portrait). This is the coordinate space for all
  `*_x` / `*_y` values. Drop the file's `width="1684pt" height="2384pt"` on render; scale
  by viewBox.
- **No per-room `<g id>`.** Room labels are loose per-character `<text>` runs, not groups.
  Groups that DO exist: `Walls`, `Windows`, `Doors`, `Door_Dashed`, `Elevation_Lines`,
  `Funiture` (sic), `SanitoryFixture` (sic), `Balcony`.
- **Actual rooms** (from the text labels + the Balcony group): **Bedroom 1, Bedroom 2,
  Living Room, Kitchen, Hallway, Bathroom, Balcony** (7). The earlier seed (Lounge / Bed 1 /
  Bed 2 / Hall / Bathroom / Balcony) is **wrong** — re-seed with these 7. Balcony can set
  `rom_svg_id = 'Balcony'`; every other room has no group, so it uses `rom_x`/`rom_y`.
- Corrected seed SQL is in the discussion; the earlier seed can be fixed with a couple of
  `UPDATE`s + `INSERT` for Kitchen (or delete all `trom_room` rows and re-insert).

### BUILT 2026-09-06 — `PlanAdmin` (the /owner "Plan" tab maintenance UI)
- [x] `src/lib/floorplan.ts` — `readFloorPlan()` server util: reads
      `docs/floorplan/floorplan.svg`, returns `{ inner, viewBox, width, height }`.
- [x] `src/ui/owner/PlanCanvas.tsx` — one `<svg viewBox>` with the source markup
      (`dangerouslySetInnerHTML` on a `<g>`) + a marker overlay + a transparent hit `<rect>`;
      pointer → viewBox coords via `getScreenCTM().inverse()`.
- [x] `src/ui/owner/PlanAdmin.tsx` — pane switcher (Items / Rooms / Areas / Kinds), one
      edit form per pane (single selected row), "Place on plan" click-to-set x/y, row-picker
      buttons, delete via `MyConfirmDialog`. nextjs-shared `MyInput` / `MyButton` /
      `MyTextarea` / `MyToggle` / `MySelect` / `MyConfirmDialog`. CRUD via the
      `rooms/areas/kinds/items.ts` server actions, `caller: 'PlanAdmin'`.
- [x] `src/ui/owner/PlanAdminLoader.tsx` — `next/dynamic({ ssr:false })` wrapper.
- [x] `src/app/owner/page.tsx` — now `async`; reads the plan and passes it to the Plan tab.
      `PlanAdminPending.tsx` deleted.
- [x] `npx tsc --noEmit` passes.
- **Local `Labelled` helper** (label above a control) used across the four form shapes —
  the flagged "avoid four near-copies" extraction, kept minimal (no per-entity config
  abstraction; each pane's fields are written out).
- **Not done (later):** drag-to-move existing markers; the guest-facing plan render + search.

--- superseded design notes (kept for reference) ---
Replaces `PlanAdminPending`. Client component via a `next/dynamic({ ssr:false })` loader.

- **Inline the plan**: a server util `src/lib/floorplan.ts` reads
  `docs/floorplan/floorplan.svg` and returns the inner markup (everything between `<svg …>`
  and `</svg>`). A server wrapper passes that string to `<PlanAdmin>` (client). PlanAdmin
  renders ONE `<svg viewBox="0 0 1683.6 2383.92">` containing: a `<g>` with the source
  markup via `dangerouslySetInnerHTML`, then an overlay `<g>` for entity markers. Shared
  `<svg>` ⇒ shared coords.
- **Panes** (a simple local tab switcher, not `OwnerPage` — that's the outer tab):
  - **Rooms** — list + form: `MyInput` name, `MyInput` `rom_svg_id` (optional), `MyInput`
    number sort, "Place on plan" → click sets `rom_x`/`rom_y`. Delete via `MyConfirmDialog`.
  - **Areas** — list + form: `MyInput` name, room `MySelect`, sort, "Place on plan" →
    `are_x`/`are_y`. Delete confirm.
  - **Kinds** — list + form: `MyInput` name / icon / sort. Delete confirm. (already seeded)
  - **Items** — the everyday pane. Form: `MyInput` label / aliases / position, kind
    `MySelect` (from `tknd_kind`), room `MySelect`, area `MySelect` (filtered to the chosen
    room), `MyTextarea` help, `MyToggle` `showDefault`, optional "Place on plan" →
    `itm_x`/`itm_y`. Delete confirm.
- **Place-on-plan**: a button arms placement for the row being edited; the next click on the
  `<svg>` converts pointer → viewBox coords (`svg.getScreenCTM().inverse()`) and fills x/y;
  the marker shows live. (Drag-to-move existing markers is a later nice-to-have.)
- CRUD via the `src/lib/{rooms,areas,kinds,items}.ts` server actions, `caller: 'PlanAdmin'`.
- **Shared shape:** each pane is "marker list + add/edit form + delete-confirm". Propose a
  small local `EntityPane` / `PlanMarker` helper to avoid four near-copies — confirm the
  extraction at #code time before building it (global CLAUDE.md "catch duplication").

### BUILT 2026-09-06 — floor plan on the home page (first guest-view slice)
- [x] `src/ui/FloorPlanSvg.tsx` — read-only inline `<svg viewBox>` render of the source
      markup, scaled to width, scroll wrapper for the tall portrait plan.
- [x] `src/app/page.tsx` — now `async`; `readFloorPlan()` → renders the "Bristol House"
      title + `<FloorPlanSvg>`. No markers / search / text sections yet.
- [x] `npx tsc --noEmit` passes.

### DEFERRED — still to come
- [ ] Room / item **markers** on the home-page plan (needs the guest data fetch).
- [ ] The **search box** over items / areas / rooms.
- [ ] Zoom / pan controls for the plan.
- [ ] Guest **text sections** rendered from `tcnt_content` (WiFi, directions, check-out, …).
- [ ] Drag-to-move markers in `PlanAdmin` (rooms/items — areas already drag-drawn).
- [x] User feedback 2026-09-14: left-justify the home page (`/`) — title and floor plan —
      instead of centered. Dropped `mx-auto` from `src/app/page.tsx`'s wrapper div;
      `max-w-3xl` kept.

### BUILT 2026-09-14 — Areas become named, coloured rectangles
User request: Areas should be rectangles (not just points), nameable and colourable, so they
can double as guest wayfinding regions *and* as a way to mark up SVG alignment issues to
discuss (in place of external screenshots). Manual SQL run by user first:
`ALTER TABLE public.tare_area ADD COLUMN are_w numeric;` /
`ADD COLUMN are_h numeric;` / `ADD COLUMN are_colour character varying;`
- [x] `src/lib/structures.ts` — `Area` gains `w`, `h`, `colour` (all nullable)
- [x] `src/lib/areas.ts` — CRUD reads/writes `are_w`/`are_h`/`are_colour`; extracted a shared
      `columnValuePairs` helper (matches the `items.ts`/`content.ts` pattern)
- [x] `src/ui/owner/PlanCanvas.tsx` — new `placingRect`/`onPlaceRect` props; a background
      **drag** (mousedown → move → mouseup) reports the dragged rectangle in viewBox units,
      with a live dashed preview while dragging; a `PlanMarker` with `w`/`h` set renders as a
      filled/stroked, named rectangle instead of a pin
- [x] `src/ui/owner/PlanAdmin.tsx` — Areas pane: colour picker (`MyInput type='color'`),
      "Draw on plan" (drag) replaces "Place on plan" for this pane only; Rooms/Items keep the
      single-click point flow unchanged; area markers pass `w`/`h`/`colour` through
- [x] `npx tsc --noEmit` passes

### SVG fix — Bedroom 1 top wall (proposed, pending #code) — 2026-09-14
User marked it with an Area: `are_areid=1` "external wall", room Bedroom 1, rect
x=193,y=341,w=1444,h=120 (`are_colour` `#3b82f6`) — spans the whole top exterior wall.
Confirms earlier investigation: `docs/floorplan/floorplan.svg`'s `Walls` group, the 3rd
`<path>` (informally "path8") draws Bedroom 1's own top wall recessed at **y=448.79**
(x=257.83→672.4), while the rest of the top exterior wall runs at **y=413.35** (true
corner already at 222.40,413.35). Fix: change path8's two `448.78723` values to
`413.35416`, extending Bedroom 1 north by ~35 units to meet the same line — matches
"bedroom 1 needs to be made bigger to align". `path4` (`M672.3976,448.78723
L672.3976,413.35416`, a tiny connector) becomes a redundant floating tick once fixed —
remove it too.
- [ ] **Open question:** a separate small notch at x=757.44–784.01 (part of the
      Bedroom1/Bedroom2 partition wall meeting the exterior, in path13) also touches
      y=448.79 — likely just wall-thickness detail, not part of the recess. Leaving it
      alone unless the user says otherwise.

### Still open — guest-visibility of Areas
Areas render only in `/owner` Plan tab right now (guest home page has no markers yet). Once
the guest-facing render is built, decide whether every area shows to guests or only some
(e.g. a `are_show_guest` flag) — annotation-style areas (marking SVG issues) shouldn't leak
onto the public page. Not decided yet; flagged so it isn't silently resolved later.

## Phase 2 — Cleaner routes (stub, needs its own design)
- [ ] A separate route set for cleaners (task lists, checklists, notes), distinct from the
      guest guide. Likely its own DB-backed content and access separation from the public
      pages.

## Changes
### docs/guest-info-checklist.md
- New file — fill-in checklist covering all 11 guest-guide sections, for the user to
  complete and return.

### src/app/dashboard/ (deleted)
- Removed infostore's "entries" feature (layout.tsx, page.tsx) — imported a non-existent
  `@/src/lib/entries` module; nothing to do with the guest guide.

### lib/ (deleted)
- Removed empty top-level directory carried over from the infostore copy.

### tsconfig.tsbuildinfo (deleted)
- Removed stale TypeScript build cache from the infostore copy; regenerated on next build.

### src/app/layout.tsx
- Metadata title/description changed from InfoStore to Bristol House. `DevLayoutHeader`
  and the `POSTGRES_DATABASE_LOCATION` read left in place (a database is planned).

### package.json
- Fixed `name` typo `bristol-hoouse` → `bristol-house`.

### node_modules / package-lock.json
- `npm install --legacy-peer-deps` — 60 top-level packages, key versions as pinned
  (`next` 16.2.9, `nextjs-shared` 2.1.84, `react`/`react-dom` 19.2.8, `pg` 8.23.0,
  `@neondatabase/serverless` 1.1.0, `tailwindcss` 4.3.3, `typescript` 6.0.3,
  `@heroicons/react` 2.2.0). `npx tsc --noEmit` passes clean after the scaffold cleanup.
  npm reports 3 high-severity advisories — left as-is (not auto-fixed).

### scripts/schema.sql
- Populated the empty file with the current `xlg_logging` definition (13 columns, IDENTITY
  PK), copied from `node_modules/nextjs-shared/scripts/schema.sql` — the source of truth.
  Note: infostore's own schema.sql carries a stale 6-column version; not used here.
- Table already created in `local_bristol-house` by the user.

### .env.locallocal (user edit) / package.json (user edit)
- `.env.locallocal` now points at `local_bristol-house` (user `postgres` / password redacted /
  `localhost:5432`), `POSTGRES_DATABASE_LOCATION=local`, `PORT=4090`.
- package.json `locallocal`/`localprod` scripts now use ports 4090 / 4092.
- `.env.localprod` left on infostore values — prod not set up yet.

### Custom skeleton — built then fully reverted (2026-09-06)
- Briefly added `src/lib/guestGuide.ts`, `src/lib/constants.ts`, and
  `src/ui/{Section,Field,WifiBlock,FloorPlan,QrSection}.tsx` plus a full `GuestGuidePage`.
- All removed the same day on user direction ("use shared components, do not create your
  own"). Net effect on the repo: none of these files exist.

### src/app/page.tsx
- Replaced the InfoStore welcome page with a minimal `HomePage` — just
  `<h1>Bristol House</h1>` inside a `max-w-2xl` container. Guest-guide content comes later,
  built from nextjs-shared components.

### src/app/layout.tsx
- Metadata → "Bristol House". Body classes left at the infostore baseline
  (`bg-white text-gray-900`) — the short-lived `dark:` variants were reverted with the
  skeleton. `DevLayoutHeader` + `POSTGRES_DATABASE_LOCATION` read unchanged.

### src/app/owner/page.tsx
- Added `persistKey='owner-main'` (CONSUMING_PROJECTS.md §8) so the active tab survives
  navigation. Tabs unchanged: Logging / Cache / Session Storage, all nextjs-shared panels.

### src/app/owner/cache/ , src/app/owner/logging/ (deleted)
- `owner/cache/` carried a hand-written `layout.tsx` (§8: consuming projects must use
  `OwnerLayout`, never a custom owner layout) plus an orphan nested `/owner/cache/cache`
  route. `owner/logging/` was an orphan standalone route — Logging is already an
  `OwnerPage` tab. Nothing linked to either (`DevLayoutHeader` has no `extraLinks`).

### scripts/schema.sql (Phase 2 foundation, 2026-09-06)
- Added 5 tables: `trom_room` (`rom_*`), `tare_area` (`are_*`), `tknd_kind` (`knd_*`),
  `titm_item` (`itm_*`), `tcnt_content` (`cnt_*`). IDENTITY PKs, no `REFERENCES`/`CASCADE`,
  cross-table ids are plain integers. `tcnt_content` has `UNIQUE (cnt_section, cnt_key)`.
  User must run the CREATE + seed SQL (in the completion message) in pgAdmin4.

### src/lib/structures.ts (new)
- `Room` / `Area` / `Kind` / `Item` / `Content` row types; fields are the column names
  minus the table-id prefix (`rom_svg_id` → `svgId`, `itm_show_default` → `showDefault`).

### src/lib/rooms.ts, areas.ts, kinds.ts, items.ts, content.ts (new)
- `'use server'` CRUD per table via nextjs-shared `table_fetch` / `table_write` /
  `table_update` / `table_delete`. `caller` threaded through; admin reads pass
  `skipCache: true`; `fetchContent`/`fetchItems` (public reads) allow the cache,
  `fetchContentLive`/`fetchItemsLive` don't. Row → type mapping in a local `map*` helper.

### src/lib/constants.ts (new)
- Re-created. `GUEST_GUIDE_SITE_URL` placeholder + `KIND_MARKER_STYLE` (kind name → colour/
  glyph) + `KIND_MARKER_STYLE_DEFAULT`.

### src/ui/owner/ContentAdmin.tsx, ContentAdminLoader.tsx (new)
- The `/owner` **Content** tab. Lists `tcnt_content` grouped by section; edit label/value/
  sort in place, add rows, delete with `MyConfirmDialog`. nextjs-shared `MyInput` /
  `MyButton` / `MyConfirmDialog` only. Loader wraps it in `next/dynamic({ ssr: false })`
  (§10).

### src/ui/owner/PlanAdminPending.tsx (new)
- Placeholder for the `/owner` **Plan** tab until `docs/floorplan/floorplan.svg` exists.

### src/app/owner/page.tsx
- Added **Plan** and **Content** tabs ahead of the shared Logging / Cache / Session Storage
  tabs. Now `async`: reads `docs/floorplan/floorplan.svg` via `readFloorPlan()` and passes
  `svgInner` + `viewBox` to `PlanAdminLoader`.

### src/app/page.tsx (home page — floor plan added), src/ui/FloorPlanSvg.tsx (new)
- `page.tsx` is now an `async` server component: `readFloorPlan()` → renders the "Bristol
  House" heading + `<FloorPlanSvg>` (read-only inline SVG, scaled to width). Markers, search
  and `tcnt_content` text sections are still deferred.

### src/lib/floorplan.ts, src/ui/owner/PlanCanvas.tsx, PlanAdmin.tsx, PlanAdminLoader.tsx (new); PlanAdminPending.tsx (deleted)
- `readFloorPlan()` server util → `{ inner, viewBox, width, height }` from the SVG file.
- `PlanCanvas` — inline plan + marker overlay in one `<svg>`; click-to-place coordinate
  transform.
- `PlanAdmin` — Items / Rooms / Areas / Kinds maintenance: pane switcher, one form per pane,
  row-picker buttons, "Place on plan", delete-confirm. All nextjs-shared inputs; CRUD via
  the Phase-2 server actions. Local `Labelled` helper for the shared field shape.
- `PlanAdminLoader` — `next/dynamic({ ssr:false })` wrapper. `PlanAdminPending` removed.

### src/app/page.tsx (2026-09-14)
- Dropped `mx-auto` from the wrapper div so the title and floor plan are left-justified
  instead of centered on the page. `max-w-3xl` unchanged.

### src/lib/structures.ts, areas.ts (2026-09-14 — rectangle areas)
- `Area` gains `w`, `h`, `colour` (nullable). `areas.ts` CRUD now reads/writes
  `are_w`/`are_h`/`are_colour`; column list extracted into a shared `columnValuePairs`
  helper used by both `writeArea` and `updateArea`.

### src/ui/owner/PlanCanvas.tsx (2026-09-14 — rectangle areas)
- Added `placingRect`/`onPlaceRect` — a background mousedown/mousemove/mouseup drag reports
  the dragged rectangle (viewBox units, min 10×10) with a live dashed preview. A `PlanMarker`
  now optionally carries `w`/`h`; when set it renders as a named, coloured rectangle
  (fill + stroke in the marker's colour) instead of a circular pin.

### src/ui/owner/PlanAdmin.tsx (2026-09-14 — rectangle areas)
- `FormState` gains `w`, `h`, `colour` (default `#3b82f6`). Areas pane: colour picker,
  "Draw on plan" (drag, via the new `placingRect`) replaces "Place on plan" — Rooms/Items
  are unaffected (still single-click point placement). `selectRow`/`save`/`buildMarkers`
  updated to carry the new fields through.

## Testing
Covers the home page, owner route, the Content tab and the Plan tab maintenance UI.
Guest-facing plan render + search is still to come.

**Run first (manual, pgAdmin4 on `local_bristol-house`):**
1. The CREATE TABLE + seed SQL from the earlier #code completion message (if not already run).
2. The corrected room seed:
```
DELETE FROM public.trom_room;
INSERT INTO public.trom_room (rom_name, rom_svg_id, rom_sort) VALUES
  ('Bedroom 1', NULL, 1), ('Bedroom 2', NULL, 2), ('Living Room', NULL, 3),
  ('Kitchen', NULL, 4), ('Hallway', NULL, 5), ('Bathroom', NULL, 6), ('Balcony', 'Balcony', 7);
```

- [ ] `npm run locallocal`, open http://localhost:4090 — the **floor plan renders** below the "Bristol House" heading (works even with no rooms/items added)
- [ ] The title and floor plan are **left-justified** (flush with the left edge inside the page padding), not centered in the window
- [ ] Open http://localhost:4090/owner
- [ ] **Plan** tab → the floor-plan SVG renders on the left; pane switcher (Items / Rooms / Areas / Kinds) on the right
- [ ] **Rooms** pane → the 7 seeded rooms show as row buttons. Select "Kitchen" → **Place on plan** → click the kitchen area → x/y fills, a teal marker appears → **Save** → switch pane and back → marker persists
- [ ] **Kinds** pane → 6 seeded kinds; add one, edit it, delete it (confirm dialog)
- [ ] **Areas** pane → run the 3 `ALTER TABLE public.tare_area ADD COLUMN …` statements in pgAdmin4 first if not already done
- [ ] **Areas** pane → **+ New**, name "Airing cupboard", Room Bathroom, pick a colour, click **Draw on plan** and drag a box on the plan → a dashed preview follows the drag, then a coloured rectangle with the name appears at the dragged position → **Save** → switch pane and back → rectangle persists at the same position/size/colour
- [ ] Click that area's rectangle → the form loads its values (including the colour swatch) → resize by re-dragging **Draw on plan** → **Save** → persists
- [ ] Delete the area → confirm → rectangle gone
- [ ] **Rooms**/**Items** panes still use single-click **Place on plan** (unchanged) — confirm dragging isn't required there
- [ ] **Items** pane → **+ New** → label "Hair dryer", any Kind, Room "Bedroom 2", Position "top shelf", **Place on plan**, toggle "Show on plan by default" on → **Save** → coloured marker with the label
- [ ] Click that item's marker → the form loads its values → change Position → **Save** → persists
- [ ] Delete the item → confirm → marker gone
- [ ] **Content** tab → add / edit / delete a row (section `wifi`, key `network`, …) still works
- [ ] **Logging** tab → `table_write` / `table_update` / `table_delete` rows, caller `PlanAdmin` / `ContentAdmin`
- [ ] From /owner, go to / and back → last tab restored (`persistKey`)
- [ ] `npm run build` completes with no errors
