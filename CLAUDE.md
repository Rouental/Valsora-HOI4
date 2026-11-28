# Valsora — HOI4 total conversion

Turns the author's hand-drawn fictional world (paint.net `.pdn`) into a Hearts of Iron IV
map. Game version: **1.19.3** (the author's game updated itself to 1.19.4, "War Effort", in late October 2026: the
interface's screens, made from 1.19.3's, lack its new elements, the error.log of 2026-11-02; they wait for 1.19.4's files
in `Rouental/HOI4-Files`). The mod installs as `mod/valsora_test` in
`Documents/Paradox Interactive/Hearts of Iron IV/` (on the author's machine Documents sits
under OneDrive — keep that segment in any absolute path). Valsora takes place in **2036**:
the game starts on 1 January 2036 (see "2036" under Decisions worth keeping).

The map is the author's drawing at game size, 5120×2560: its land, rivers and the countries and states they
outline region by region (161 nations on the map, 221 countries with the releasables and the civil war's), and the
sea provinces their friend Merlo drew. Rouental is the built-out nation (leaders, focus tree, civil war, army); the
rest have set rulers and the game's generic content, moved to 2036. The interface is the author's art deco design,
the Valsora Deco UI (`deco_ui/`). The Gazetteer, a web site, lets the author's friends fill in their own nations.

**Where things are written down:**
- this file: the short manual (rules, one line per decision, the pipeline in brief) and where things stand; in full:
  `docs/MAP_PIPELINE.md` (the map, every script, what HOI4 requires, vanilla switched off), `docs/DECISIONS.md`,
  `docs/CONTENT.md` (nations, ideologies, cultures, superevents);
- `docs/NATIONS.md`: every nation, who named and decided what; `docs/HISTORY.md`: the build's history, date by
  date; `docs/PROBLEM_LOG.md`: every problem, its cause and its fix;
- `docs/EDITING.md`: the author's guide to the `.pdn`; `docs/GAZETTEER.md`: the Gazetteer (and how it works, for Claude:
  `docs/GAZETTEER_INTERNALS.md`; every function of the site, for the author to sort: `docs/GAZETTEER_FUNCTIONS.md`);
  `docs/HANDOFF_MERLO.md`: for Merlo's Claude; `deco_ui/CLAUDE.md`: the interface's own manual (its versions:
  `deco_ui/docs/VERSIONS.md`); `docs/WORKFLOW.md`: how a map update goes, and what makes it faster for both sides;
- proposals waiting for the author: `docs/TECH_TREE_2036.md`, `docs/BORDER_LIMIT.md`,
  `deco_ui/art/proposals/`, the larger flags' test version (`docs/HD_FLAGS_TEST.md`); plans: `docs/ROUENTAL_ARMY.md`,
  `docs/CIVIL_WAR_NOTES.md`, `docs/ROUENTAL_ESTATES.md` (the three estates in place of the three powers, 2026-10-22).

## Layout

```
source/     the author's .pdn files, flags, portraits, names, the Gazetteer's facts, vanilla's changed files
scripts/    the pipeline (run_all.sh runs it all; common.py holds every setting)
dist/       what gets committed for the author: the mod zip, drawing canvases, previews
work/       intermediates, gitignored (decoded .pdn layers are 3.5 GB)
build/      the unzipped mod, gitignored
deco_ui/    the Valsora Deco UI, the mod's interface (its own CLAUDE.md; see below)
docs/       the records (nations, history, problems), the author's guides, proposals
```

## Read before you change

This file is the short manual, loaded into every session; the detail is in `docs/`, moved there word for word on
2026-10-17 (the efficiency night). Read the part you are about to touch first:
- the map, the `.pdn`, any script of the pipeline, what HOI4 requires, the vanilla content switched off:
  `docs/MAP_PIPELINE.md`;
- a decision below, in full with the author's words: `docs/DECISIONS.md`;
- nations, leaders, ideologies, cultures, superevents (`nations.py`, `ideologies.py`, `cultures.py`, `superevents.py`):
  `docs/CONTENT.md`;
- the interface: `deco_ui/CLAUDE.md` (and its versions, `deco_ui/docs/VERSIONS.md`); the Gazetteer:
  `docs/GAZETTEER_INTERNALS.md`.
New detail goes into those files; this one gets a line.

## The map and the pipeline (in full: `docs/MAP_PIPELINE.md`)

- **The editable map** is `source/HOI4 Mod Map.pdn`, exactly game size (5120×2560, one pixel = one map pixel), a layer
  per kind of game data found **by name** (Heightmap, Terrain, Rivers, Continents, Provinces, Strategic Regions, Ocean
  Province Lines, States, Countries ...). The author's editing layers are "Necessary ..." (Borders, States, Provinces,
  Names, Major / Minor Rivers, Cities), plus Subregions / Subnames (releasables' land) and "Should be an island!";
  references and notes are ignored. Their guide is `docs/EDITING.md`: keep it in step with `read_layers.py`.
- **Refer to places by `capital:TAG` or by pixel, never by province id**: ids follow reading order and shift.
  Countries are matched by exact colour to `common.COUNTRIES`; everything else is decided per province by majority.
- **Rebuild:** `sh scripts/run_all.sh` from the repo root (about 2 minutes; `read_layers.py` is skipped while its
  inputs are unchanged, `FORCE=1` reruns it; logs in `work/logs/`). Needs `pip install -r requirements.txt`. Output is
  deterministic, the zip included. **A clean `check_mod.py` run is the bar for shipping a build**; run
  `scripts/mutation_test.py` after any change to `check_mod.py`, and add a break for every new check.
- **When the author sends a `.pdn`** (each step in `docs/MAP_PIPELINE.md`): `pdn_check.py` the upload;
  `pdn_diff.py CURRENT UPLOAD` (every change and where, before/after pictures in `work/pdn_diff/`, and the areas the
  moved country lines enclose); if their copy is older than ours, merge (keep our game layers, take their own layers; when ours of their layers changed since too, only the pixels they changed since the version they started from, `pdn_diff.py BASE UPLOAD` with BASE from git: 2026-10-29, Arovannea's state lines drawn after 10-21-3);
  then as needed `pdn_tools.py owners` (settle the moved borders; plan first, `--apply`), `apply_outlines.py` (new
  outlines), `regroup_states.py --recut` (their state lines; the provinces the lines cut are cut again; it redoes every country with lines of its own, so keep its result only where the lines changed: `docs/PROBLEM_LOG.md`, 2026-10-18; `--only=TAG,...` those countries alone),
  `pdn_tools.py provinces` (their province lines), `pdn_tools.py channel` / `necks` (islands to cut free), `river_provinces.py`
  (after new rivers, `--since=BASE.pdn` the new ones alone; `river_borders.py TAG` for a nation of small drawn provinces or the Gazetteer's rivers, then `--rekey`, the first time `--from=MAP.pdn`, the map the site was published from), `pdn_tools.py areas` (the marked deserts and jungles coarse; after a build); rebuild; `state_map.py` for the newly drawn states to name; send the `.pdn` back, dated (`docs/MAP_VERSIONS.md`).
- **The scripts** (each one's detail in `docs/MAP_PIPELINE.md`'s table): the build (`readpdn`, `read_layers`,
  `build_mod`, `deco_ui`, `check_mod`, `export_canvas`, `package`, with `nations`, `cultures`, `ideologies`,
  `superevents`, `superevents_deco`, `test_events`, `minimap`, `globe`, `vanilla_parts`, `straits`, `borders`;
  `rouental_ui` after `deco_ui`: Rouental's governorates and three estates windows, its data `rouental_realm`, its
  previews `rouental_preview`, the estates' symbols by hand `estate_symbols`);
  by hand on the `.pdn` (`pdn_tools`, `apply_outlines`, `regroup_states`, `sea_provinces`, `river_provinces`, `river_borders`,
  `merge_provinces`, `land_regions`, `fief_states` (a nation's states from the author's fief map), `governorates` (a
  nation's governorates: their states, `--apply` their strategic regions), `pdn_diff`, `pdn_check`, `pdn_dotnet` (paint.net's own reader, .NET), `pdn_recover`, `writepdn`, `nrbf`, `organic`, `rivers`);
  flags (`import_flags`, `fit_flag`); after a build, reports and maps (`country_list`, `nation_sheet`, `collages`,
  `state_map`, `region_map`, `border_report`, `province_picker` (a nation's provinces to group, a private claude.ai page; the groups applied with `pdn_tools.py join`), `superevent_preview`, and the Valsora Atlas `atlas_export` +
  `atlas.html`, the build in a browser, not in the mod: `docs/ATLAS.md`); the Gazetteer (`facts_export`, `gazetteer`,
  `gazetteer_site`, `publish_site.sh`, `requests_made` (the players' traits and spirits), `tests/gazetteer/`); vanilla (`vanilla_sync`, `pdxscript`); tests not in the
  game (`terrain_test`, `usnistan_prototype`, `coarse_preview`); `build_flags15.sh` (the larger flags' test version).
- **HOI4's hard rules** (all checked by `check_mod.py`): the map is 5120×2560 (the largest size under the game's cap);
  **at most 65,536 province borders** (2,716 left on 2026-10-29; new land is cut at ~190 px; `borders.py` counts); provinces
  one 4-connected blob of 16+ px, no 2×2 window of four provinces; `definition.csv` CRLF; localisation UTF-8 with BOM;
  every province in one strategic region, a state's provinces in one, naval regions contiguous; the map files exactly
  map-sized. Map errors crash on launch unless the game runs with `-debug`: always test with it.
- **Vanilla content**: Earth's history, events, decisions, AI strategies, on_actions and bookmarks are switched off
  (`replace_path`, the same lines in `descriptor.mod` and the launcher's `valsora_test.mod`); vanilla's generic content
  comes back as the mod's own (`source/vanilla/`), with stand-ins for what Earth's content still names; the generic
  advisors and theorists too since 2026-10-21 (`vanilla_parts.generic_advisors`, Earth's cases out).

## Decisions worth keeping (each in full: `docs/DECISIONS.md`)

- **2036** (author, 2026-10-14): everything the game dates moves a hundred years (clock, tech tree years, generic
  content's dates, names with years; equipment keeps vanilla's `year`); `check_mod.py` fails on any 18xx or 19xx date.
- **Railways wait** (author, 2026-10-15): only the lines drawn on the Gazetteer; don't generate a network until asked.
- **Province sizes by terrain** (author, 2026-10-15): deserts and the like may get larger provinces once the Terrain
  layer is painted; Rouental keeps its dense ones. The guide's numbers (2026-10-17): usually Cardonia's ~160 px,
  down to ~120 for crowded land, 300 to 800 for empty land.
- **The mod's zip stays in `dist/`, committed** (author, 2026-10-15) and is sent in the chat too. This session can't
  publish releases (GitHub answers 403): the Releases page, when it comes, is the author's to publish by hand; don't
  work around that. Old zips stay in the history unless the author says otherwise.
- **Test content until the first public build** (author, 2026-10-15): Devlon's spirits and Rouental's test decisions
  stay until the author takes them out.
- **Read the `.pdn` directly** (its format: `docs/DECISIONS.md`); the placeholder mode's layout of the continents
  (rigid blocks, scale 0.375, straits traced, islets dropped, Antarctica removed) is history now that the author draws
  at game size.
- **The areas layer** (author, 2026-10-18): red is impassable desert, "like the big African deserts that are one
  massive province" (one province a state, `impassable = yes`); yellow desert; green with red stripes impassable jungle
  (2026-10-19); white tundra, white with red impassable tundra (2026-10-20: the game's snowy plains, 600 px provinces);
  the lines round them on Necessary States are states too (`scripts/areas.py`, `pdn_tools.py areas`).
- **Rouental's governorates are shown first, played later** (author, 2026-10-21: "They should be shown, and will
  eventually affect play. They'll hook into the levy system"): its 26 (`source/governorates_ROU.json`, the fief map's
  rough patches until the author draws the Governorate Lines) are its strategic regions (`scripts/governorates.py`;
  Terres Séparées two, South and North Montvallée, 2026-10-21), and the state panel says each state's governorate and
  "Royal Fief" for the eleven, Rêverie among them (`build_mod.state_lines`). In the game they are **Généralités** (author,
  2026-10-22: "Let's go with Généralité for the name of the districts": "Généralité of X" until the author renames them, de / du later); the code and files keep
  "governorate".
- **Rouental's states are its fiefs** (author, 2026-10-20: "Let's go with the 30 pixel version"): the author's fief map
  `source/Rouental Fiefs.pdn` read onto the game map by `fief_states.py` (each fief of 30 game px a state, the smaller
  merged into a neighbour, crownland with crownland, within the governorate); its lines on Necessary States.
- **No bricks are left** (2026-10-15): every lake is one province and all land is cut like an outlined patch.
- **Enclosed water becomes lakes**; the two inland seas with islands are navigable sea.
- **Sea provinces and sea regions are Merlo's** (2026-10-12, the author's friend; `sea_provinces.py`), seamless across
  the wrap; `strategic_regions.py` and `pdn_tools.py sea_zones` refuse to run on the map.
- **Region colours**: sea regions always blues, land regions never blue, cyan or indigo.
- **Land strategic regions are made from the nations** (`land_regions.py`, 2026-10-16), 137 of them.
- **Countries**:
  - Placeholders (one per continent) are left out once they own nothing; only Merlovich (AIS) is left.
  - Two starts on 1 January 2036: Valsora (Rouental, Merlovich) and the Vale of Reibonne (the Association's eight);
    two, because with one the game skips its scenario screen and Back loops.
  - Colours follow the flags (author); `pdn_tools.py recolour Countries OLD=NEW` keeps the `.pdn` in step.
  - **Every nation's record**, who drew, named and decided what and when, is `docs/NATIONS.md`. As built: 221
    countries in the mod, the 161 on the map and 60 that own nothing at the start (Rouental's 13 releasables,
    Belekria's 9 republics, Krionik's 3 principalities, 5 realms, Visokagorod (Sangrád until 2026-10-20), 3 ports and
    Formosa (the Gazetteer's), Arovannea's 17 (the Gazetteer's, 2026-10-23 and 2026-10-29), Pakitsk, the civil war's 7; the Sisterhood removed 2026-10-20); `dist/countries.md` lists them.
    Off the map but kept in `COUNTRIES`: the United States of Solitas and Russovichia.
  - **A new or changed nation** (the rules the record kept to):
    - The author's are the names, governments, formal names and rulers, and whatever else they name. Claude picks
      the rest (tag, map colour, adjective, culture), says so in the record and in a code comment (`# Claude's
      guess`), and tells the author.
    - It needs `COUNTRIES` (`common.py`: tag, name, adjective, map colour), `FORMAL_NAMES`, `LEADERS` (every ruler
      is a set character), a culture (`cultures.TAG_CULTURE`) and a flag (`source/flags/TAG.png`; without one, a
      stripe in its map colour), and a dated paragraph in `docs/NATIONS.md`.
    - All tags were checked against vanilla `common/country_tags`; new tags must be too: not the base game's
      (`source/vanilla/index/tags.txt`), nor its tag aliases (`tag_aliases.txt`, 2026-11-02: South Yucanoa came out
      SOU, "alias is already existing tag SOU"; `check_mod.py` fails on one), nor ours. File names are ASCII (`Cotefer`).
    - Its land is cut from the author's outlines by `apply_outlines.py` (`OWNERS` seeds by pixel, `LEAVE` for land
      the lines close off by accident); islands go with the labels the author writes beside them, and labels
      written on Necessary Borders are moved to Necessary Names. Land changes hands with `pdn_tools.py`: `give`
      (whole states), `attach` (a piece joins the new owner's nearest state), `border` and `cede` (along a moved
      line), `owners` (every moved line at once).
    - A map colour comes from the flag where there is one, and moves off a neighbour's it would merge with. A flag
      that comes later doesn't change the colour unless the author asks.
    - Flags in another shape are fitted to 82:52 without stretching (`fit_flag.py`).
  - The adjectives of the neighbours are guesses; the author may rename them.
- **State names** are the author's, in `source/state_names.json` ("x,y" of a pixel inside the state, since ids shift);
  unnamed states are "Country N"; `state_map.py` numbers a country's states for naming.
- **Localisation keys are our own** (`VAL_STATE_n`, `VAL_REGION_n`); victory point names reuse vanilla's
  `VICTORY_POINTS_<id>` keys in `localisation/english/replace/`.

## Nation content, ideologies, cultures, superevents (in full: `docs/CONTENT.md`)

- **Rouental (ROU)** is the built-out nation: its states are its fiefs (2026-10-20; the ten Royal Fiefs all on the map since 2026-10-21, Aurifort and Brassard, and Rêverie the eleventh; since 2026-10-23 Concorde et Volonté, the Oriental Territories, one of them and Jourdain et Moterre not, `nations.ROYAL_FIEFS`; the author's 13 groups applied the same day: 167 states, 216 provinces), capital Rêverie (`nations.CAPITALS`), Roland II Cahun and Serelle Cahun
  (`common/characters/ROU.txt`), a focus tree of five mutually exclusive paths (Polite, Kick Out Your Brother, Steady
  As She Goes, Rudely with Execute the Prince and the Rouentaise civil war, Accept Reality), the Association of
  Reibonnaise States, the Feudal Army spirit and the royal host (Elite since 2026-10-21; mechanized but the two armoured divisions and the 12th, motorized in Concorde), its 26 governorates (its
  strategic regions, a line on the state panel; HMMLA rises in all eleven Royal Fiefs); since 2026-10-21, night, the
  mockups in game, bare bones (`scripts/rouental_ui.py`): the Governorates category and its map of the realm, and on the
  politics screen the three estates (since 2026-10-23, in place of the three powers: the First Estate the Voix Anserra IX's
  (Mahaut VI until 2026-10-22), the Second Tara Blanchart's (democratic Rouental's leader still), the Third's champion to
  be named; Royal Authority; whom the Court follows, Roland or Serelle; the symbols inside the triangle). Merlovich (AIS) has its own focus tree. Every other
  country has its set ruler, generated characters, the generic focus tree and a generic infantry army.
- **Gender**: HOI4 takes a character without `gender = female` for a man; the author's women carry it
  (`nations.GENDERS`, the hand-made blocks), the Gazetteer's characters by their page's choice; never from a name.
- **Every ruler is a set character** (author, 2026-09-30): `nations.LEADERS` gives each tag its sub-ideologies, the
  first leads; `cultures.leaders` makes them (`TAG_leader_<subtype>`, never `TAG_<subtype>`), names unique map-wide,
  famous surnames drawn again (`cultures.DRAW_AGAIN`). Named generated rulers: `nations.NAMED_LEADERS`.
- **`recruit_character` is ignored outside history files**: recruit every character in the country history.
- **Five ideologies** (`ideologies.py`): vanilla's keys, the author's names (`fascism` Authoritarian, `neutrality`
  Monarchist, `theocracy` new); sub-ideologies are the author's (`ideologies.SUBTYPES`), each description starting with
  its name; every `set_popularities` lists all five.
- **Map colours come from `common/countries/colors.txt`**; colour per government by cosmetic tags `TAG_GOV_<IDEOLOGY>`
  (never `TAG_<IDEOLOGY>`: its flag would clash on Windows, which ignores case).
- **Releasables**: `nations.RELEASABLE` (by state name), `nations.SUBREGIONS` (from the Subregions layer), cores on
  others' states `nations.CORES`, an owner without its core `nations.NO_OWNER_CORE`; subjects by `set_autonomy` (the
  mod's own Protectorate; the puppet level without its "no fascist overlord" clause).
- **Cultures** (`cultures.py`): generic portraits, name lists, graphical culture and scientists per continent and
  country, since vanilla's are keyed by Earth continents.
- **Superevents** (`superevents.py`, `superevents_deco.py`): TNO-style windows built from vanilla pieces; songs must
  belong to a music station; the Deco UI's board measures every text against its box.
- **Flags** are `source/flags/TAG.png` (any size; `TAG_<ideology>.png` while that ideology rules).

## The Gazetteer (`docs/GAZETTEER.md`; the working detail: `docs/GAZETTEER_INTERNALS.md`)

A web site, **https://rouental.github.io/Valsora-HOI4/**, where the author's friends fill in their own nations (author,
2026-10-14), each behind a password the author gives them: names and governments, rulers, party leaders, political
advisors, generals, admirals and other advisors with the base game's traits (commanders with their skill and stats),
companies of the base game's kinds (arms makers as military-industrial organisations and designers, industrial
concerns), flags, releasables, suggestions and requests, and what the game already has (the author's own characters,
as Roland and Serelle, and the releasables and civil war risers of `nations.py`), changed over the game's; once a
nation's states
are the author's own lines, its map facts too (state names and buildings, cities, terrain, rivers, railways, supply
hubs). `scripts/gazetteer.html` is the page (`gazetteer_site.py` builds the site, `facts_export.py` its map data); the
atlas is the author's Firebase project `valsora-hoi4` (Firestore). Read `docs/GAZETTEER_INTERNALS.md` before changing
the page, its rules or its import.
- **Rules that must hold:**
  - Never commit a password (they stay in `work/`) or the author's Google address: the Firestore rules
    (`source/gazetteer_site/firestore.rules`) say `OWNER_EMAIL`, and the author pastes them in the console with their
    address. After changing the rules, ask them to paste them again.
  - Without its password a nation can be neither listed nor changed (the rules allow `get` and `list` only inside a
    nation's folder, no `{path=**}`); `owner/*` is the admins' alone; only the author changes admins, and only the
    author starts over (Owner tools › Start over, asked twice; the rules keep `planned/reset` the author's).
  - Map tools wait for a nation's states (author, 2026-10-15: "once their state borders have been set in the mod, full
    customization would be unlocked"): `gazetteer.finals`, or `planned/unlock` set by the author; the import drops a
    closed nation's map facts.
  - Only the author's Claude publishes the site (`gh-pages`, allowed for it alone: "it's ok to put it on a new branch").
- **Republish** after map changes: `sh scripts/publish_site.sh "message"`; test the page first, after
  `python3 scripts/facts_export.py`: `python3 tests/gazetteer/run.py`, `traits.py`, `companies.py`, `ingame.py`,
  `reset.py`, `guide.py`, `stale.py`, `gender.py`, `impassable.py`, `release_remove.py`, `borders.py` and `answers.py`
  (same folder).
- **Into the mod:** the author's **Save every nation as a file**, then `python3 scripts/gazetteer.py import FILE`
  (`source/gazetteer/<TAG>.json`, pictures in `source/gazetteer/assets/`, flags of HOI4's shape into `source/flags/`),
  a rebuild (`river_provinces.py` first after new rivers), `gazetteer.py suggestions` if there are any, and
  `gazetteer.py status`, which lists the open requests and what is left to do by hand: tell the author those.
  **Requested traits and national spirits are made, in the game unless the author declines them** (author,
  2026-11-02: "Created traits should be shown as applied to the character, unless I veto it, in which case it should
  be removed"): Claude turns each new one (`status`: "to make") into the game's modifiers in `scripts/requests_made.py`
  (`source/vanilla/index/modifiers.txt`; what has no modifier goes in `said`), a trait on the character its request
  names, a spirit on the nation from the start; the page shows them so at once, and the author's Decline (with a reason
  the player sees next time they open their page) takes them out. A
  nation's facts win over the `.pdn` and `nations.py` for that nation; hand-made characters (`HAND_MADE`) are changed
  where they are, within their ideology (`gazetteer.patch_characters`), and their copies (`nations.COPIES`) follow.
  Without facts the build is byte-identical. `GAZETTEER_DIR` / `GAZETTEER_FLAGS` point the scripts at other folders
  (tests: never import a test file into `source/gazetteer/`).

## Deco UI (`deco_ui/`): part of the mod (its manual: `deco_ui/CLAUDE.md`; its versions: `deco_ui/docs/VERSIONS.md`)

**The Valsora Deco UI** is the author's art deco interface, part of the Valsora mod since v0.5 (2026-10-14; author: "roll the UI mod into the main Valsora mod, but with the knowledge that I might eventually want it taken out again ... I'd like to simplify things to only have the one install"). Read `deco_ui/CLAUDE.md` before touching the UI. In short:
- **One switch:** `DECO_UI` in `scripts/common.py`. True: `scripts/deco_ui.py` (after `build_mod.py`)
  copies `deco_ui/valsora_deco_ui/` into the build, and `minimap.py` draws the minimap in its style. False:
  the game's own interface (`build_mod.py` empties the build first, so nothing of the Deco UI is left).
- The build makes the Deco UI's Valsora-dependent files itself, so they can't go stale: the long-name trigger
  (`deco_ui/tools/long_names.py`: names too long for the medallion's large font) and the politics screen
  (`make_politics.py`, from Valsora's own `countrypoliticsview.gui`, kept in `work/deco_base/`; its
  sub-ideologies are those Valsora names, 39). The only file both ship is that one (`deco_ui.REPLACES`).
- Everything else (textures, fonts, the game screens it patches) is built by hand with the game's files at
  hand: `CHROMIUM_PATH=/opt/pw-browsers/chromium python3 tools/build_all.py` in `deco_ui/`, after the
  vanilla links its section 3 lists (`deco_ui/reference/valsora` is `build/valsora_test`); then rebuild
  Valsora. `validate_preview.py` must end with `PROBLEMS: none`. `gen_textures.py` redraws only the textures whose
  drawing changed (`--all` redraws all); after a redraw, `python3 tools/restore_noise.py` puts back those that changed
  only by anti-aliasing noise.
- `check_mod.py` checks the merged mod: the Deco UI's localisation in the game's 9 languages (only its files
  may be other than English), its politics screen's five 19 px party rows, every kind of sprite in a .gfx, and
  sprites the game's own .gui files name without defining (`source/vanilla/index/gui_undefined_sprites.txt`).
  A game sprite (`source/vanilla/index/sprites.txt`) in a game .gfx the Deco UI ships patched (`nationalfocusview.gfx`)
  may point at the game's own texture; a texture in a folder of ours (`valsora…`, `VAL/`) must be shipped
  (mutation-tested). Every letter of the mod's English text and name lists must be in every font in `gfx/fonts`
  (2026-10-16: Plaija's Vietnamese names; the fonts have Vietnamese since, composed where a face lacks it; the factory
  diamond, U+25C6, only in the value fonts that draw it; mutation-tested).
- Its `reference/` (the game's files, git-ignored) must never be committed: it is Paradox's content.
- **Now v0.12.5** (2026-11-02: the occupied territories' list ends on the screen, its margin grown with the 72 px the panels' content moved: `deco_ui/CLAUDE.md`, section 6); every earlier version and what the author saw of it: `deco_ui/docs/VERSIONS.md`. v0.9's restyled screens are one commit, `8dece16`: `git revert 8dece16` and a rebuild of both take them out. Previews that show the game's own art stay in the git-ignored `deco_ui/build/` and are only sent to the author. Proposals not in the mod, waiting for the author: `deco_ui/art/proposals/` (the larger flags: "don't add anything to do with it into the mod yet").

## Current state

Where things stand now; the history, date by date, is `docs/HISTORY.md` (add each day's entry at its top). What this
section said until 2026-11-28 (the counts' history, what was seen in game when, the long list waiting on the author) is
at the end of `docs/HISTORY.md`, word for word.

- **The build** (2026-11-02): 21,302 provinces, 62,820 province borders (2,716 free of HOI4's 65,536,
  `docs/BORDER_LIMIT.md`), 3,362 states (31 impassable, one province each and without supply hubs or troops:
  Arovannea's ten from its page, Usnistan's deserts and the Cultists' jungle from the areas layer), 206 strategic
  regions (164 land: 137 made from the nations on 2026-10-16 by `land_regions.py`, and Rouental's 27 governorates; 42
  sea), 419 strait crossings, 221 countries (161 on the map, 105 of those with a flag of their own), the states of 64
  nations drawn lines (`gazetteer.finals`). Rouental's rivers run 97 % on borders, map-wide 93 %. The four great powers,
  great in name for now: Krionik, Kampf, Sarkis, Fraxhemark. Two starts, both on 1 January 2036. The Deco UI v0.12.5.
- **The Gazetteer's facts are in the mod**: the author's export of 2026-10-29 (33 nations; Arovannea's map facts
  re-keyed after its provinces were cut along its rivers); the requested traits and spirits made
  (`requests_made.py`). `gazetteer_fetch.py` reads the site directly once the author adds a read-only service account's
  key (`docs/GAZETTEER_INTERNALS.md`). The 1.5 times larger flags are a test beside the mod (`docs/HD_FLAGS_TEST.md`).
- **Seen in game last: 2026-10-22** (the governorates and the three powers, bare bones: "Looks great so far"). Not yet
  seen: everything since (the Deco UI v0.12.3 to v0.12.5, the three estates, the builds since), and from before, the
  two starts, Vilna and Placeholdgrad. The author's checklist: `deco_ui/valsora_deco_ui/README.txt` (Things to check).
- **Waiting on the author**: `dist/open_questions.md` (keep it in step). First of all: the game's 1.19.4 files into
  `Rouental/HOI4-Files` (the interface to make again from them); the land regions' proposal
  (`dist/region_proposal/`); the proposals for Rouental's placeholders (`docs/ROUENTAL_PLACEHOLDERS.md`, not to be acted
  on until the author says); the Cultists' and Meddacah's state names; Arovannea's made traits and spirits (Claude's
  readings).
- **Sessions start ready** (2026-11-28): the personal cloud environment "Valsora" (Valsora-HOI4 and HOI4-Files) has a
  setup script that installs `requirements.txt`, builds the mod (`work/`, `build/`; its log
  `/tmp/valsora_setup_build.log`) and links the Deco UI's `reference/` when HOI4-Files is checked out beside it.

## Known gaps

1. **States**: 100 of the 161 nations on the map (2026-10-19) have states Claude cut from their
   outlines (`apply_outlines.py`, about 1,300 px each), not lines of the author's; their Gazetteer map tools stay
   closed until the author draws them. The old `.pdn`'s country colours, moved to the new layout, are its Notes
   layer.
2. **Terrain** is plains everywhere; there are no trees, and the
   relief is noise. A generated terrain (with its own relief) exists as a test only, `terrain_test.py`
   (2026-10-12): the author said not to add it to the mod yet. It follows the author's geography where they gave
   it (the Vale of Reibonne). Rivers are only where the author or their friend drew them; railways wait (the
   author, 2026-10-15): there are none.
3. **Country content**: Rouental (leaders, focus tree, civil war, royal host) and Merlovich (focus tree) are built
   out; every other country has its set ruler, generated characters, the generic focus tree and a generic infantry
   army. Generic portraits and name lists exist (see Cultures), scientists' too since 2026-10-14.
4. **What still reads as the 1940s**: the tech tree's names, descriptions and pictures (its dates are 2036's;
   `docs/TECH_TREE_2036.md` is a proposal), the 3D models, and the game's own pictures inside the side panels (the
   Deco UI's proposals wait for approval).
5. **Province borders**: 2,716 left under HOI4's limit (62,820 of 65,536, 2026-10-29: the new rivers and the Cultists' jungle gave back 63; 2026-10-23: Rouental's fiefs took 291, its rivers 3, Aurifort 3, its 13 groups gave back 36, Zwintern's states and Tige's third took 45, Arovannea's 87 drawn states 516; the
   coarse deserts gave back 1,368 on 2026-10-18), for the states still to be drawn (`docs/BORDER_LIMIT.md`).

## Working with the author

**Keep `docs/PROBLEM_LOG.md` up to date** (author, 2026-09-30): every error or problem,
its cause and its fix, newest first.

**Every time the author sends a `.pdn`, send `source/HOI4 Mod Map.pdn` back when done**
(author, 2026-09-30), so their copy has every edit. Their upload may be based on an
older version (the 2026-09-30 one predated the sea zones and recolours): diff its game
layers against `source/` first, and merge, keeping the current game layers and taking
their own layers (outlines, rivers, names, references) from the upload.

**Send the map dated** (author, 2026-10-18: "start dating the map as you send it. If the map changes multiple times in
a day, do something like 10/17-2, 10/17-3"; they keep the copies as backups): a copy named for the day the map last
changed, `HOI4 Mod Map 10-17.pdn`, then `10-17-2`, `10-17-3` for later versions that day; the repository's file keeps
its plain name. `docs/MAP_VERSIONS.md` lists every name sent with its fingerprint, so an unchanged map keeps its name
and the next number is known.

**Vanilla reference files** (2026-10-14): the author's private repo `Rouental/HOI4-Files`
holds a copy of their 1.19.3 install under `HOI4 Files/`: common, events, history,
interface, localisation (every language), map, portraits (with
`998_scientist_portraits.txt`) and, since later that day, `gfx/` at the repo's root (leader
portraits, interface images, minimap, FX shaders; a sparse checkout without the font
textures, models and event pictures is enough, 2.6 GB). Attach it to a session with the
Valsora repo and clone it to `/home/user/hoi4-files`; check vanilla there before searching
mirrors or other mods. It is Paradox's content: never copy it wholesale into this public
repo (single vanilla files the mod overrides, like `source/interface/`, are fine).

The author tests in-game and reports crashes and `error.log`. They cannot see the
pipeline, so always say which files changed and how to install:
1. Delete `mod/valsora_test/` and `mod/valsora_test.mod`.
2. Unzip `dist/valsora_test.zip` into `mod/`; it contains both.
3. Launch with `-debug`.
