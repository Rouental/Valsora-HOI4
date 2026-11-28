# The Deco UI in the Valsora mod: versions and what was seen in game

Moved out of the root `CLAUDE.md` word for word on 2026-10-17 (it keeps the essentials). `deco_ui/CLAUDE.md` is the interface's full manual; this is what each version did and what the author saw of it.

## Deco UI (`deco_ui/`): part of the mod

**The Valsora Deco UI** is the author's art deco interface, made with another Claude session (v0.1–v0.4.4)
and moved here on 2026-10-14 (v0.4.5–v0.4.8 the same day: the politics screen flush under the top bar,
styled tooltips). **Since v0.5 (2026-10-14, later) it is part of the Valsora mod** (author: "roll the UI mod
into the main Valsora mod, but with the knowledge that I might eventually want it taken out again ... I'd like
to simplify things to only have the one install"): a restyled top bar, every side panel (the politics screen
re-laid to its mockup; 16 others flush under the top bar with a notch for the flag medallion and a deco header,
v0.5), the state panel, focus tree, map modes and minimap (v0.5), main menu (the Valsora background) and a core
skin. `deco_ui/CLAUDE.md` is its full handoff guide (engine facts, generators, what is confirmed in game); read
it before touching the UI. In short:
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
- There is no separate release any more (`dist/valsora_deco_ui.zip` was removed). The author was told to delete
  the old `mod/valsora_deco_ui/` and `mod/valsora_deco_ui.mod` and take it out of the playset: left in, it
  loads after Valsora and puts its older files back.
- Its `reference/` (the game's files, git-ignored) must never be committed: it is Paradox's content.
- **v0.6 and v0.7** (2026-10-15, not yet seen in game): the focus tree after its mockup (v0.6; the focus icons are
  the game's, as the author asked); the army bar (`make_leadergroups.py`, textures `lg_*`, numbers in
  `layout_armybar.py`) and the events (`make_events.py`, textures `ev_*`) in the deco style at the game's paths and
  sizes (v0.7). Their previews, `deco_ui/build/preview_armybar.png` and `preview_events.png`, show the game's art
  beside ours, so they stay in the git-ignored `build/` and are only sent to the author.
- **v0.8** (2026-10-15, the second night, not yet seen in game): **the game's own fonts** redrawn in the deco faces at
  their paths (`deco_ui/tools/game_fonts.py`, 28 fonts: tooltips, lists, the designer, leader and unit screens,
  settings, window titles; the author: "could you switch to the art deco fonts throughout the UI? for example,
  currently the title of Roland is displayed in the base game's font"), a size or two under the game's so its text
  keeps fitting the game's boxes; the army bar's play / stop row centred over each general; event options centred
  between the picture and the card's edge; a gilt Valsoran globe in the middle of WORLD NEWS. A mockup of **larger
  flags** is in `deco_ui/art/proposals/hd_flags/`, **not in the mod** (author: "Maybe do a mockup of how it could look,
  but don't add anything to do with it into the mod yet"): it needs the seven flags we have only at 82 x 52.
- **v0.8.1** (2026-10-15, later): the news masthead is **VALSORAN (globe) STANDARD** (the author: WORLD NEWS "still looks
  lopsided ... maybe swap to something like "Valsoran Standard" or Clarion or Dispatch ... so both words are the same
  length"), the globe redrawn to read at 60 px, and the news page centred under it. Other names:
  `deco_ui/art/proposals/news_masthead/`. The author kept it (2026-10-15).
- **v0.8.2** (2026-10-15, the third round, from the author's screenshots of v0.8.1): the superevent shows one title
  and Valsora rising in its crest; the event cards' crest is a stepped keystone (`deco_ui/tools/crests.py`); a long
  option's three lines fit (`valsora_deco_option_14`); a name of two lines shows both under the flag
  (`layout.NAME_SLACK`); the selected armies' badges, the air wings and the operatives start below the medallion
  (`make_mapviews.py`); the news globe is lit. Options for the globe and the crests: `deco_ui/art/proposals/news_globe/`
  and `crests/`. The larger flags' test version is drawn from the same tools (`VALSORA_FLAG_SCALE`).
- **v0.9** (2026-10-16, the night, not yet seen in game; the author: "do 1 (though be prepared to possibly revert
  it,)"): the research trees and the doctrine screen under the focus tree's notched header (`make_research.py`; the
  research file is Valsora's, made again by `scripts/deco_ui.py`, REPLACES), the designers' and commander pickers'
  pictures (`designer_art.py`), the faction's members' flags on the politics screen, the hot-join window below the
  medallion, and `medallion_check.py` (a window under the medallion fails the Deco UI's build). The restyled screens
  are one commit, `8dece16`: `git revert 8dece16` and a rebuild of both take them out. The focus in progress in the
  focus tree's header, a bar under a focus and a one-spirit card have no hook in the game (`deco_ui/CLAUDE.md` section
  12). **Four loading screens** from Valsora's map were drawn as a proposal (`deco_ui/art/proposals/loading_screens/`:
  "don't add them yet"); they were in the mod in v0.10 only (out again in v0.10.1, kept for later).
- **v0.10** (2026-10-17, not yet seen in game; the author: "Please start applying the proposed changes to all the UI
  screens"): every suggestion of `deco_ui/docs/SCREEN_INVENTORY.md` and more, as pictures at the game's paths and sizes
  with its layouts kept: the loading screens (`deco_ui/tools/make_loading.py`, in the background list after the menu's
  picture) and a gilt loading bar; scroll bars and sliders; the selected armies', fleets' and operatives' badges; the
  battle plan toolbar; the land and naval battles; the diplomatic action windows, a gilt line emblem per action; game
  setup; the window frames and popup headers the core skin had missed; the settings, the trade offer and other windows
  seen now and then. One art module per screen (`deco_ui/tools/*_art.py`, `ART_MODULES`), each with a preview beside
  the game's (only sent: the game's art).
- **v0.10.1** (2026-10-17, later, not yet seen in game; from the author's screenshots of v0.10): the loading pictures
  out of the mod again until the map is final (the author: "The globe map should be kept for later ... the map's not
  finalized quite yet"; the loading screen showed the game's own pictures anyway, and game setup had taken the last of
  ours as its background), kept by `make_loading.py` (into `deco_ui/build/`, `--into-mod` to put them back); no corner
  brackets on the loading boxes and the battle plan bar, its icons centred; game setup a card wider for "Other
  countries", its details tidied and the ideology wheel as on the politics screen (`make_setup.py`); the logistics
  values a size smaller; the decision counts beside the seal; the division designer's combat width and the commanders'
  skill centred (the game rounds centred text up, measured on the screenshots); the fleet panel's long names fit; the
  news story a size smaller so it ends above the page's rule.
- **v0.10.2** (2026-10-18, not yet seen in game; from the author's screenshots of v0.10.1 and a mockup): the flag
  medallion after the author's mockup ("a rough mockup of how I'd like the flag box to look"): a gilt rim on the flag,
  a gilt line round its mat and two stepped gilt brackets at each corner (`layout.FLAG_MARGIN`, `FRAME_LINE`,
  `FRAME_STEPS`), the corner diamonds gone; the name 1 px right ("it looks like the name isn't centered?": the game
  centres a line on its advances, the last letter's tracking included; `layout.NAME_SHIFT`); the experience badges
  centred at the foot of the army, navy and air buttons, their numbers centred ("The xp bars should be at the bottom
  center ... The xp number should be centered in the box"; the digits' y measured on the screenshot); the factories
  military, naval, civilian ("to match the order in the list"); the faction card's flags eleven a row ("room for a few
  more in each row"); the state panel's flag and name clear of its corner bracket ("the decorative corner in the top
  left is covered by the flag"); the country and leader events without corner brackets ("The corners of this look
  weird. It seems like you have a lot of trouble with this particular decorative element": one big bracket in one
  corner, two small ones at the foot, none under the back button; the double chamfered frame is the corner now); the
  Release Nation window's list of states scrolling above its checkboxes (`make_popups.py`, the game's
  `popupwindow.gui` with one change: "This screen overflows"); the state panel's resistance and compliance in two rows
  inside the claims band, their bars the panel's gilt wells, amber to coral and jade ("Compliance and resistance look
  out of place": the second row ran over the State Modifiers rule, the bars the game's).
- **v0.10.3** (2026-10-18, later, not yet seen in game; the author's screenshot of v0.10.2: "The notification is still
  a dot, rather than the shape I specified"): the decision counts on plates of their own, each the shape of its
  shoulder of the medallion (the author's red outline of 2026-10-17: the shoulder from the plate's edge to the step,
  its corner by the seal cut off), in the game's four colours, the number centred on it (`layout.DEC_PLATE`,
  `DEC_CUT`; sprites `GFX_valsora_deco_dec_count_left` / `_right`; v0.10.1 had only moved the game's round badge into
  the shoulder). The game's shared `topbar_alert_bg` stays the round badge for the intelligence agency's, the
  prototypes', the trade contracts' and the officer corps' counts.
- **v0.10.4** (2026-10-18, evening, not yet seen in game; the author: "continuing to stylized the other screens in Deco
  style. One specific one is the diplomacy screen ... Yep, redraw the pictures. One thing I'd definitely like in
  particular is to have the leader portrait stylized the same way others are"): the diplomacy panel's own pictures at
  the game's paths and sizes (`diplomacy_art.py`, `dv_`): the leader's frame an arched opening in a chamfered gilt
  plate (as the leader events' and the army bar's; the plate ends where the politics block covers the game's frame),
  the flag's frame as the medallion's, the politics block (a gilt socket for the pie, wells for the texts, a fan where
  the game had its laurel and flags), the pie's ring, the national focus button's three frames, its progress frame, the
  national spirits band with its label's tab, the header strip, the country list's binding, the unity and text wells,
  the short window header. The filter strip and the opinion box stay the game's: its icons are painted into them.
- **v0.11** (2026-10-18, night, not yet seen in game; the author's findings in v0.10.2 to v0.10.4 and their go-ahead):
  - the top bar: military factories green, civilian orange, naval still blue ("military factories should be green,
    civilians should be orange"); the decision plates 2 px taller, their tops on the gilt rule of the step ("Their tops
    should be level with the rest of the bar ... Their bottoms should remain anchored": `layout.DEC_RAISE`); the
    logistics cell's values 2 px higher and their bars 3 ("Logistics numbers are running into each other": in game the
    values sat 2 px lower than planned, 1 px under the bar above); the music button the tray's left end, its full
    height, in a double gilt frame with its lower left corner cut and hatched (the author's mockup; the tray's step is
    gone: `layout.PLAYLIST`, `RTRAY_CUT`, `gen_textures.music_button`);
  - the diplomacy and intel tabs (their shared header and the diplomacy tab's leader block, `diplomacy_art.py`,
    `layout_panels.DIPLO`): the flag's frame the bar's 71 px tall and level with it, from the tabs' left edge ("the bar
    with ideology, stability, names, etc. should be level with the flag"); the names stop at the opinion box, a long one
    cut with "..." ("the leader's name can run off the screen"); the portrait as the politics screen's (its arch, rims,
    diamond and sunburst), flatter, the portrait at 0.66 so a square one fits whole ("larger portraits like Krionik's
    start to get cut off"); the pie a donut in a gilt ring as the politics screen's (`pol_piechart_overlay`, also the
    faction and setup screens'); the left column's wells centred on the pie and the focus icon, the icon in an octagon
    ("Focus icon isn't centered"); the focus button's fan gone for stepped corners and gilt diamonds ("a repeat of the
    election box is boring");
  - the side panels' own pictures, the drafts of 2026-10-18 (`make_panel_pictures.py`: the translated ones and v0.7's
    hand-drawn ones; "All the other stylization looks good, I'd like you to add them to the mod"), less the army, navy
    and air overview's and the intelligence agency's ("Keep the art for navy, army, air, and intelligence tabs, at least
    for this pass"); the research picture's box with equal margins in what the panel shows (538 of its 548 px) and the
    atom and circuits centred in it ("better centered and aligned to the box it's in");
  - the decisions tab (`decisions_art.py`, `dc_`: "Stylize the decisions tab as well"): the events box a lacquer plate
    with the title's tab, the category header with a round socket for its medallion and a well for its name, the
    decision rows (grey, jade, steel), the event rows, the status lights as diamonds, the checkboxes, the fold button,
    the description's tile; the events box's title and rows in the Deco UI's light faces (they were typewriter ink on
    paper: `layout_panels.DECISION_FONTS`, `make_panels` `toplevel_attrs`). The envelopes, timer and event-type strips
    stay the game's (icons);
  - the focus tree's filter icons centred in their octagons (the game's 27 px icons at its (8, 7) sat 3 px right and
    3 px low in ours: `layout_focus.FILTER_ICON`).
  Proposals, not in the mod: the game's icons redrawn in the Deco style (`proposals_icons.py`, `art/proposals/icons/`:
  the resources, the focus filters, the production screen's icons and add-a-line buttons, the decisions' envelopes;
  the author: "make an attempt at recreating them as close as possible, but in the Deco aesthetic").
- **Proposals for the side panels' own pictures** (research, production, the market, the overview strip, the
  intelligence agency, the spirit banners) were in `deco_ui/art/proposals/panel_pictures/`; all but the overview strip
  and the agency's went in with v0.11.

- **v0.11.1** (2026-10-19, not yet seen in game; the author's screenshots of v0.11: "Please also style the music
  controlller and the music player to better match the ui, and in the case of the controller popup, make it fit in
  better as currently it just kinda pops in our of nowhere. Trade screen has off artifacts and lines. The production
  screen doesn't have any boxes"):
  - the music player (`music_art.py`, `mu_`; `make_music.py` for `musicplayer.gui`): the faceplate a lacquer plate
    with the track's well and a gilt loudspeaker in a sunburst either side (the game's megaphones), the control rail
    under it, the buttons chamfered plates with gilt glyphs (previous, play / pause, next, the station's music, shuffle
    and shuffle off), the volume's gilt fill, the station box a lacquer plate with the top bar's note and its title in
    gilt capitals; the track list keeps its ivory sheet (the typewriter text is dark), its rules and margin bronze, the
    playing track's pointer jade, a disabled track's line oxblood. Preview `build/preview_music.png` (+ `_vanilla`);
  - the controller (`toggle_music_commands_win`): a tab hanging from the tray under the music button
    (`music_art.TAB`), sliding down from behind the tray (the game slid its strip in from the right, out of nothing),
    its three buttons as the player's;
  - the production lines and the trade rows (`production_art.py`, `pl_`): drawn by hand from the game's measured
    layout instead of `make_panel_pictures.py`'s automatic translation, which had lost the line's boxes (the
    equipment's plate, the factory slots, the resource wells) and turned the game's scratches into gilt specks along
    the trade rows (`make_panel_pictures.DRAWN`).

- **v0.12.5** (2026-11-02, not yet seen in game; from the author's screenshot of the occupied territories' list of
  releasables: "When doing releasables, I can't scroll all the way to the bottom"): **the occupied territories' list
  ends on the screen**. The game's list is as tall as its container (`100%`, not `100%%` to the edge) and takes off
  the container's own y (190) with its bottom margin (195); v0.5 moved the container 72 px down for the notch and left
  the margin, so the list ran some 67 px under the screen's bottom with its last countries in it. The margin grows
  with the move (267, `layout_panels.PANELS["occupation"]`'s `inner_attrs`); the other panels' lists run to the
  window's edge (`100%%` or a negative height), which moving down only shortens.

- **v0.12.4** (2026-10-23, not yet seen in game; from the author's screenshot of the diplomacy tab, Kalaistan): **the
  national spirits inside their band** ("I noticed that spirits don't fit in the bar"): the game puts their row level
  with the band's title, so a spirit's 64 px icon stood 3 px over the top of the well `diplomacy_art.spirits_band`
  draws under the title's tab; `national_spirit_container` 8 px lower (`layout_panels.DIPLO`) sits them 5 px inside
  its top and bottom, the over-defined grid's two rows of small icons too.

- **v0.12.3** (2026-10-21, later still, not yet seen in game; the author saw v0.12.2: "The governorate line on the
  states worked just fine!", "Army HQ cards seem to work"; and sent screenshots of the commander pickers, the load
  window and the declare war window):
  - **the commander pickers' foot buttons** ("For both the army and navy, the show officers and unassign buttons are
    cut off"): the game's `unitleaderwindow.gui` anchors them 32 px above a 590 px window's foot, its button pictures
    36 px with a blank foot; the Deco UI's 34 px buttons are drawn to their last row, so their rim ran past the window
    and was clipped. `tools/make_buttons.py` (new) ships the game's file with them at y -36, centred in the picture's
    footer band (`BUTTON_Y`; the army's, the navy's and the faction commander's window);
  - **the load and save windows' Back and Load** ("Load and back are running into each other"): the game's own layout
    overlaps them by 3 px (x 100 and 245, 148 px buttons; `ingamemenu.gui`), hidden by its soft-edged pictures;
    `make_buttons.py` sets them 10 px apart on the window's foot picture (`BACK_X`, `GO_X`);
  - **the declare war window's emblem** ("The declare war screen should use the same crossed swords as the battle
    screen, at least for now"): the icon set's `swords`, the land battle's attacker medallion's, for the crossed blades
    (`diplo_art.SPECS`); the confirmation popups' war medallion keeps the blades;
  - `preview_designers.py` draws the mod's copy of a window where it ships one.

- **v0.12.2** (2026-10-21, seen in game the same day: the governorate line and the Army HQ cards work; made from the author's screenshots of the Army HQ card and the diplomacy tab):
  - **no more traced pictures** ("with a lot of the things you've generated recently, there's these weird sloppy lines
    and missing pieces of the design. I've brought it up a few times, and it seems to keep happening"): the 26 pictures
    `make_panel_pictures.py` made by tracing the game's art (`proposals_panel_mockups.translate()`, and the spymaster's
    `photo_plate()`) are drawn by hand, each measured against the elements its .gui puts on it: the officer corps
    (`panelpics_a_art.py`, `pa_`: the Army HQ card with a well for the template's icon and one for its name, the
    spirits' cards with an octagonal well, the army, navy and air banners, the high command and theorists' plates, the
    HQ ribbon), the faction screen (`panelpics_b_art.py`, `pb_`: the identity plate, the supreme commanders' cards, the
    influence chart's plate, the intelligence slots with an ivory sheet, the spymaster's plate, the doctrine plate, the
    goals' seven frames, the templates' three) and the rest (`panelpics_c_art.py`, `pc_`: the construction screen's
    top, the subview header, the logistics footer, the line chart's frame, the trade filter, the occupation screen's
    five, the theatre groups); translate() is used for nothing in the mod;
  - **a check for broken gilt** (`fragments.py`, run by `validate_preview.py`): specks and short thin strokes of gilt
    in every plate and background, calibrated on the old translations (up to 102 a picture) against the new pictures
    (0); 20 pictures with short strokes on purpose listed with their counts;
  - the diplomacy tab's focus icon inside its octagon ("focus icons aren't remaining inside the lines in the diplomacy
    tab"): 0.56 of its size instead of 0.9 (56 x 49 px inside a 55 px hairline; `layout_panels.DIPLO_FOCUS_SCALE`);
  - the state panel's stats 3-4 px higher and their column rules ending at y 98, leaving a row at the band's foot for
    Valsora's line (Rouental's governorate and Royal Fief: `layout_stateview.STATE_LINE`, written by Valsora's
    `build_mod.state_lines`).
- **v0.12.1** (2026-10-20, later, not yet seen in game; the author's screenshots of v0.12 in game):
  - the top bar's faction logo in the middle of its ring ("It looks like the faction logo isn't quite centered"): at
    scale .875, 28 px from (8, 11), exactly the ring's middle (`layout.FACTION_LOGO`; at .85 it was 0.4 px up and left);
  - the faction screen's logo in the middle of the identity box ("The logo should also be centered on the faction
    screen as well"): `header_section>faction_icon` at (68, 108), 13 and 14 px from the box's rims on all sides (the
    game's (60, 110) left it 5 px from the left rim and 15 / 12 from the top and bottom ones);
  - no line above the diplomacy portrait ("There's the remains of a line above and slightly to the left of the
    portrait"): it was the top rim and chamfer of the bar the game draws behind the tabs (`tabs_background`,
    `intel_ledger/tab_bg.dds`), showing between the tabs and the portrait's plate; the plate now starts on the
    picture's second row and covers it (`diplomacy_art.PLATE_TOP`);
  - the faction goals on a solid background ("Put the faction goals on a solid background"): the game's
    `factions/ui/faction_goals_bg.dds` (its columns tinted at a tenth's opacity, fading out) redrawn opaque, the header
    strip between gilt rules, the columns parted by gilt hairlines (`faction_art.goals_bg`, `fg_goals_bg`);
  - the state panel's icons centred ("Icons aren't centered"): the buildings' pictures in the middle of their tiles,
    the level plate and number under them (`layout_stateview.PICTURE`, `LEVEL_X`); the shared slots' well round the
    game's slot picture, which sat 5 px right and 3 down in it (`layout_stateview.SLOT`); the damage bar across the
    picture's foot instead of upright beside it, its empty part clear (the game's black bar showed beside every
    building; `sv_damage_bg`, `sv_damage`);
  - the selected army's corner ("On the army screen, a corner pokes out beyond the chamfered edge"): the division
    list's window starts level with the army's badge, and its square corner showed past the badge's chamfer; its
    background is now the thin window with cut corners (`GFX_valsora_deco_unit_list_bg`, `make_mapviews.BACKGROUNDS`;
    the 20 other windows with that tile keep their square corners);
  - **the army insignias the picker shows** ("the army icons you designed aren't there", with a screenshot of the
    picker: colour sliders and swatches, the game's red silhouettes): the picker lists only the frames
    `gfx/army_icons/army_icons.txt` names, and tints every frame not marked `color_override = no` with the army's
    colour. v0.12 had redrawn the game's 14 tintable insignias in gilt (the tint made them red silhouettes again) and
    added 50 numbered shields the list did not name. Now the 14 are Deco grey masks (a dark edge, a light line inside
    it, the face shaded from the top), the ten numbered shields are grey masks too, so the army's colour colours them
    ("a shield whose color can be changed"), frames 81 to 90, and the 14 in gilt follow as fixed-colour insignias,
    frames 91 to 104 (`insignia_art.py`; `make_insignia.py` writes the list with them and `theatreselector.gfx` with
    105 frames). That the game multiplies the colour in is **assumed** (`build/preview_insignia_picker.png` shows it
    so, crimson and blue);
  - the railway icon after the game's ("the bars go over the side of the track, and the track to the right has no
    tracks. You should try to recreate the base game icon more or less 1 to 1"): the game's switch traced from its
    46 px frame, a straight track with six sleepers and a branch with three, each rail dark-edged so the sleepers
    break under it as the game's do (`construction_art.rail`);
  - the loading screen's diamond a diamond in a diamond, after the author's drawing ("currently the one you have is off
    to the side and not quite a diamond"): a lozenge 16 x 12 px, a gilt band round a dark gap round a gilt lozenge, in
    a dark outline, drawn as an SVG on whole pixels (`gen_textures.ld_diamond`, `LD_LOZENGE`; it was a 9 px square
    turned by CSS).
  Previews: `build/preview_insignia_picker.png`, `preview_insignia.png`, `preview_diplomacy.png`,
  `preview_stateview.png`, `preview_faction_goals.png`, `preview_mapviews.png`.
  **Seen in game (v0.12, 2026-10-20):** the top bar's faction button, the faction screen, the diplomacy tab, the state
  panel, the selected army and the insignia picker (the screenshots above), and the loading screen.

- **v0.12** (2026-10-20, not yet seen in game; the author's go-ahead for every held note: "go ahead with the rest of it,
  and all the other changes I had been holding back until now"):
  - the loading screen's two diamonds alike: one size (`LD_DIAMOND = 9`), the rim bright at the free edge on both plates;
  - the diplomacy tab's leader in a gilt octagon (`diplomacy_art.CHAMFER`), its rays fading out in the frame's corners,
    the Diplomacy and Details tabs whole (the bar of `intel_ledger/tab.dds` ends 3 px above the picture's foot, where
    the game lays the leader block over it);
  - the factories, dockyards and resource deficits in the Deco icons everywhere (`production_icons_art.py`, `pf_`: the
    production lines' factory pictograms, the header's output and efficiency icons, the resource deficit strip, the text
    icons, the filter checkboxes under the factory sides); the infantry and artillery button a helmet and a towed howitzer,
    the aircraft button the air tab's jet (`proposals_icons.py`);
  - the construction screen (`construction_art.py`, `cn_`): its category headers clear of the first row of buildings
    (`diplo_details_header` holds its plate in its top 42 px), the buildings, the category medallions and the ±1/5/10
    buttons as octagons in the Deco palette, its small icons redrawn;
  - the alerts in gilt octagons (`alerts_art.py`, `al_`, the game's icons kept, centred) and 26 a row to the music tray
    (`layout.ALERTS_END = 2612`: with 1200 the game broke the row after 11, as if it read (x - start) / 2 as the row's
    width or (x + start) / 2 as the last icon's x; **assumed** from one screenshot);
  - the training bar (the deployment line) drawn by hand (`deployment_art.py`, `dl_`): no specks over the name, no stray
    oval under Add Unit;
  - the faction goals one plain plate, no folder band through the text (`faction_art.py`, `fg_`);
  - the army insignias in the Deco palette and ten numbered shields, 1 to 10, in five colours (frames 81 to 130:
    `insignia_art.py`, `ia_`; `make_insignia.py` writes `theatreselector.gfx` with 131 frames). The game gives an
    insignia no colour of its own (the picker's sliders colour the army on the map), so each number comes in crimson,
    blue, jade, lacquer and ivory.
  Previews: `build/preview_alerts.png`, `preview_loading_bar.png`, `preview_deployment.png`, `preview_faction_goals.png`,
  `preview_diplomacy.png`, `preview_insignia.png`, `preview_insignia_picker.png`, `preview_production_icons.png`,
  `preview_construction_icons.png`, `preview_construction_mock.png` (each beside the game's `_vanilla` where there is one).

- **v0.11.2** (2026-10-19, later, not yet seen in game; the author's screenshots of v0.11.1 and the notes they had held
  with v0.11, "Do not act on the following yet", now acted on):
  - **the game's icons in the Deco style, in the mod** (the author: "You haven't changed the icons yet, but maybe I
    forgot to approve that"): `icons_art.py` (`ic_`) draws `proposals_icons.py`'s fifteen at the game's paths: the
    resources strip, the focus tree's three filters, the production screen's factory, dockyard (and with its wrench),
    efficiency (and its cap) and bombing defence icons, its four add-a-line buttons, the decisions' envelopes;
  - the diplomacy tab's portrait as the politics screen's (the author: "The diplomacy view is about the same as last
    time"): the portrait at 0.72 filling a round-headed arch, its top corners under the lacquer, the sunburst on it
    (`diplomacy_art.LEADER`; v0.11 had it at 0.66 under a flatter arch with an empty cap above); the actions list's
    empty header strip hidden ("an odd and seemingly useless cut off bar visible if you scroll all the way up");
  - the loading bar's diamond whole ("Half of the diamond on the top bar in the loading screen is cut off"): the
    status plate's foot at y 84, the diamond smaller, the progress track 4 px higher (`gen_textures.ld_status`);
  - the decision count plates 1 px lower ("a little too high": `layout.DEC_RAISE` 1);
  - the production screen's resource strip under all seven cells, the cog medallions gone ("resource counts go past
    the bar": `proposals_panels.production`, the hand-drawn header);
  - the decisions' and events' icon wells centred on their icons ("Icons on the events & decisions are out of
    alignment with their boxes": `decisions_art.DECISION_WELL`, `EVENT_WELL`).
  Not changed: the `error.log`'s "Token theocracy is a dynamic token" (the politics screen's popularity of the
  Theocratic party, `[?party_popularity_100@theocracy|0]`: the game knows its own four ideologies' tokens, not ours;
  a multiplayer desync warning, harmless in single player, and no way is known to declare the token); the faction
  screen ("Odd appearance of faction screen"): asked what looks odd.

- **Held, done in v0.12: the author's notes on v0.11.2** (2026-10-19, evening, with screenshots; "do not fix these or anything else I
  send until I give you the go-ahead"). Nothing done yet:
  - the loading screen: the upper diamond (on the status plate's foot) looks odd beside the lower one (the tip's); both
    should look the same;
  - the diplomacy tab: the round-headed portrait suits it less than the politics screen; its rays stop suddenly at the
    plate's edge, where the politics screen's run on and fade out; the bottoms of the Diplomacy and Intel Ledger tab
    buttons are cut off; perhaps a gilt octagon frame instead;
  - the new military factory, civilian factory and dockyard icons everywhere the game shows those (the production
    units, the dropdown under the factory side, the resource deficit icons still the game's); the build aircraft button
    as the air tab's jet; the build infantry & artillery button a helmet and a howitzer, not a rifle;
  - the construction screen: icons running into their headers; restyle its buttons as subtle octagons and its icons
    about 1 to 1 in the Deco palette;
  - the alerts: only across half the screen (they wrap after 11 in the screenshot); they should run to the music tray
    before wrapping; their frames in the Deco style (gilt octagons), the icons kept and centred.

- **Held, done in v0.12: the author's notes of 2026-10-19, night** (screenshots; "Again, don't edit the following in the mod yet,
  though you can provide clarification and answers to my questions"). Nothing done yet:
  - the default army icons (the insignia picker's) redrawn to suit the UI, and ten new ones: the numbers 1 to 10 on a
    shield whose colour can be changed;
  - the training bar (the deployment line): its text cut off, stray lines;
  - the production modifiers' line: dockyard output, factory output "and I think one or two more" are still the game's
    icons, not the Deco UI's;
  - the faction screen's goals: the lined background at the top, a gold line, then a solid colour, like a folder, with
    the text over all of it and crossing the line (the game's goal-slot picture as `make_panel_pictures.py`'s automatic
    translation left it; to draw by hand, the text clear of the line).
  Cleared to start, as a proposal only: the Association of Reibonnaise States' emblem after the author's sketch
  (version C, `dist/emblem_proposals/reibonnaise_association/`).

## From the root manual's "Current state" (2026-10-17)

Where things stand; the history, date by date, is `docs/HISTORY.md` (add each day's entry at its top).

- **The build** (2026-10-17, the night): 20,940 provinces (20,552 land, 363 sea, 25 lakes), 61,767 province borders
  (HOI4 draws 65,536: `docs/BORDER_LIMIT.md`), 3,190 states, 179 strategic regions (137 land, made from the nations on
  2026-10-16: `land_regions.py`, not redone for the 2026-10-17 borders; 42 sea); 416 strait crossings; 193 countries
  in the mod, 160 of them on the map, 94 of those with a flag of their own (66 fly a stripe in their map colour); the
  states of 48 are the author's own lines (`gazetteer.finals`; 39 until 2026-10-17's map: Belekria, Krionik, Terreich,
  Gorbastan, Zukchiva, Sennheiser, Sminishia, West Sminishia and Hollier joined). The four great powers, one per
  ideology but Theocratic (author, 2026-10-17): Krionik (Monarchist), Kampf (Authoritarian), Sarkis (Communist),
  Fraxhemark (Democratic); great in name for now (their industry is as drawn). Two starts, both on 1 January 2036. The Deco UI is v0.10.1 (the
  author's findings on v0.10: loading pictures out until the map is final, game setup's ninth card, the battle plan
  bar, the decision counts beside the seal, the combat width and commanders' skill centred, the fleet's names, the news
  story), after v0.10 (the scroll bars, the selected units' badges, the battle plan toolbar, the battles,
  the diplomatic actions, game setup and the popups in the deco style: `deco_ui/docs/SCREEN_INVENTORY.md` counts 34
  screens restyled, 45 re-skinned, 16 still the game's), after v0.9.1 (the map's names back, the
  designers' statistics dark, the doctrine tabs clear of the name, fuel, supply and convoys in the top bar's strip and
  the alerts across to the right-hand tray, the production alert a ring round its crown), after v0.9 (the research
  trees and doctrines under a notched header, the designers' and commander pickers' pictures, the faction's members'
  flags, a check for windows under the medallion) and v0.8.4 (the focus tree's title in its header, the count
  badges and fold arrows, Vietnamese letters in every font, the small letters for names of two lines, the navy's panel
  below the medallion). The Gazetteer shows players a quick-start guide the first time they unlock a nation.
  Rouental has test decisions for every kind of event and a test superevent (`test_events.py`).
  **A blank slate** (author, 2026-10-16: "is there a way you could reset any edits made thus far? I'd like a blank
  slate. The same goes for the mod. I'd like it just as it was on the last pdn, no extra rivers or internal borders"):
  the mod is built from the `.pdn` alone, with no Gazetteer facts (`source/gazetteer/` removed: Rouental's page, its
  river, railway, terrain, cities, admiral and "Test" releasable with its flag), and Owner tools › **Start over**
  would clear the site's atlas (the author's alone, asked twice; they decided not to, 2026-10-16: "I think I'll
  actually not reset it"). The Gazetteer offers the base game's traits for every leader and takes requests for new ones,
  and has political advisors and companies (arms makers and industrial concerns of the base game's kinds, with logos;
  requests for new kinds); since 2026-10-15 (later) it shows what the game already has, editable (the author's own
  characters with their stats; Rouental's 13 releasables, its civil war's 7 risers and Belekria's Tethia), commanders'
  skill and stats, and cities' size apart from their victory points (now labelled by importance). The test version with 1.5 times larger flags is built beside the mod by
  `sh scripts/build_flags15.sh` and sent as its own zip (`docs/HD_FLAGS_TEST.md`), not put into the mod.
- **Seen in game last** (2026-10-17): the Deco UI v0.10 (the author's screenshots): the logistics "as part of the main
  bar" and the commanders' card's look liked; the loading screen showed the game's own picture, corner brackets stuck
  out of the loading boxes and the battle plan bar, its icons off centre, "Other countries" off the edge of game
  setup, its details disorganised, the combat width and the commanders' skill off centre (white on tan), the fleet's
  names running over, a news story over its rule: all fixed in v0.10.1, not yet seen. Before that (2026-10-16, later):
  the Deco UI v0.9 (the author's screenshots and `error.log`): the
  research and doctrine screens "mostly look good" and the faction's flags "look amazing"; no names on the map (the
  map font's texture too large for the game), the designers' statistics white on the ivory sheet, the doctrine tabs
  into the name under the flag, a long faction name cut off, the LEADER tag off centre, the seal's badges unequally
  far, the music button against the right-hand tray's edge and "an odd green bar" (the production alert's halo) between
  Construction and Production: all fixed in v0.9.1, not yet seen. The log's last two lines ("Invalid effect 'TAG'",
  file "") came from the console, not the mod. Before that (2026-10-16): the Deco UI v0.8.3 (the author's screenshots and `error.log`): the army bar
  looked good but for the empty cards' plus, off their chest; the decision counts were the game's round badges; the
  focus tree's title and subtitle sat on its first row of focuses, the map showed faintly through its header, and its
  shortcuts arrow was the game's copper one; the captured commanders' two tabs overlapped; one log line was ours (the
  tooltip font's base against the game's Cyrillic file); later screenshots: long names (the Kampfian Empire) against
  the flag's frame, the navy's panel under the medallion, and Plaija's Vietnamese names missing letters. All fixed in
  v0.8.4, not yet seen. The log's other lines are
  the game's own (two Workshop mods, missing Italian and German tank models, SCO's and CSA's flags). Not seen yet
  besides: the two starts, Vilna and Placeholdgrad. The Deco UI's checklist for the author is in
  `deco_ui/valsora_deco_ui/README.txt` (Things to check) and `deco_ui/CLAUDE.md` (section 10).
- **Waiting on the author:** from the 2026-10-17 map: names for the new states (`dist/state_numbers_belekria.png`,
  `_krionik`, `_terreich`, `_kurikia`, `_san_sierra`, `_sennheiser`, `_gorbastan_zukchiva`, and Cardonia's 5 and
  Hollier's 1 new ones), flags for Belekria's eight new republics, and the bump of Kieska's new land by Sombor that is
  painted as Crvenognjište (Kieska's, with a Crvenognjište core: `docs/NATIONS.md`); names for the 137 land strategic regions (`dist/region_names.md`, renumbered for the
  new regions; a first draft of every name, Claude's, is `dist/region_names_draft.md`, 2026-10-17); the wider strait crossings
  (`dist/straits_map.png`: the orange and red ones, 10-20 px; the 414 green and yellow ones are in the mod since 2026-10-17;
  `straits.py approve --max-gap 10 --add N,...`, then a rebuild);
  what the Deco UI restyles after v0.10 (`deco_ui/docs/SCREEN_INVENTORY.md`'s suggestions: the unit counters, the division
  and ship details, the trait trees ...); whether fuel, supply and convoys stay in the top bar's strip (an experiment, the author's); whether v0.9's restyled screens stay; the larger flags' test version (`docs/HD_FLAGS_TEST.md`); the panel picture proposals (on
  hold, the author: "I don't want to move ahead with the panel pictures just yet"); the tech tree (its eight questions
  answered on 2026-10-16 and recorded in `docs/TECH_TREE_2036.md`: a realistic 2036, the tree beginning where the base
  game's ends, nuclear weapons for the superpowers only, Krionik, Kampf and Fraxhemark or Sarkis as the superpowers;
  the author is still brainstorming and will say more about the tree's shape, so nothing is built until then); the other
  size options
  (`docs/SPEED_AND_SIZE.md`). Settled (2026-10-15): the news
  masthead stays VALSORAN STANDARD, its globe the ringed one, the event cards' crest the keystone; the zip stays in
  `dist/` (Decisions worth keeping, "The mod's zip").

## Moved from `deco_ui/CLAUDE.md`'s status section on 2026-11-28 (word for word)

**v0.12.4 (2026-10-23)** came before it: the diplomacy tab's national spirits 8 px
lower, inside the band (`layout_panels.DIPLO`: the game sets their row level with the title). Not yet seen in game.

**v0.12.3 (2026-10-21, later still)** came before it (`docs/VERSIONS.md`), from the author's screenshots of
v0.12.2: the commander pickers' foot buttons whole (the game's `unitleaderwindow.gui` put them where the Deco UI's
34 px buttons ran 2-3 px past the window's clipped foot) and the load and save windows' Back and Load apart (the game's
own `ingamemenu.gui` overlaps them by 3 px), both by `make_buttons.py` (new); the declare war window's emblem the land
battle's crossed swords (`diplo_art.SPECS`). Not yet seen in game. The author saw v0.12.2 the same day: the state
panel's governorate line and the Army HQ cards work.

**v0.12.2 (2026-10-21)** came before it (`docs/VERSIONS.md`): the 26 side panel pictures `make_panel_pictures.py`
traced from the game's art drawn by hand (`panelpics_a_art.py` the officer corps, `panelpics_b_art.py` the faction
screen, `panelpics_c_art.py` the rest; translate() retired: section 9's first pitfall), `fragments.py`'s check for
broken gilt in `validate_preview.py`, the diplomacy tab's focus icon at 0.56 inside its octagon, and a row at the state
panel's stats band's foot for Valsora's governorate line (`layout_stateview.STATE_LINE`). Not yet seen in game.

**v0.12.1 (2026-10-20, later)** came before it, from the author's screenshots of v0.12: the
faction logo centred in the top bar's ring and the faction screen's box, no line above the diplomacy portrait
(`diplomacy_art.PLATE_TOP`), the faction goals on an opaque background (`faction_art.goals_bg`), the state panel's
building pictures centred in their tiles and slots and the damage bar across their foot (`layout_stateview.PICTURE`,
`SLOT`), the division list's corners cut (`GFX_valsora_deco_unit_list_bg`), the railway icon traced from the game's
(`construction_art.rail`), the loading diamond a lozenge in a lozenge (`gen_textures.ld_diamond`), and the army
insignias as the picker really works: it lists only what `gfx/army_icons/army_icons.txt` names and tints every frame
not marked `color_override = no`, so the 14 tintable ones are Deco grey masks, the ten numbered shields grey masks too
(frames 81-90), and the 14 in gilt fixed-colour copies (91-104; `make_insignia.py` writes the list). **Not yet seen in
game.**

**v0.12 (2026-10-20)** came before it (`docs/VERSIONS.md`): every note the author had held, done at once
(made by three helpers side by side, each with a texture manifest of its own): the loading diamonds alike, the diplomacy
leader in a gilt octagon and its tabs whole, the factory and dockyard icons everywhere (`production_icons_art.py`,
`pf_`), the construction screen's octagons (`construction_art.py`, `cn_`), the alerts in gilt octagons to the music
tray (`alerts_art.py`, `al_`; `layout.ALERTS_END`), the training bar (`deployment_art.py`, `dl_`), the faction goals
(`faction_art.py`, `fg_`), the insignias and ten numbered shields (`insignia_art.py`, `ia_`, `make_insignia.py`).
**Not yet seen in game.**

**v0.11.2 (2026-10-19, later)** came before it (`docs/VERSIONS.md`): the game's icons in the Deco style in the
mod (`icons_art.py`, `ic_`, the approved proposals of `proposals_icons.py`), the diplomacy portrait filling its arch as
the politics screen's (`diplomacy_art.LEADER`) and the actions list's empty header hidden, the loading bar's diamond
whole, the decision plates 1 px lower (`layout.DEC_RAISE`), the production header's resource strip under all seven
cells, the decisions' and events' icon wells on their icons (`decisions_art.DECISION_WELL`, `EVENT_WELL`). **Not yet
seen in game.**

**v0.11.1 (2026-10-19)** came before it: the music player in the deco style
(`music_art.py`, `mu_`; `make_music.py` for `musicplayer.gui`'s station box), the top bar's music controller a tab hanging
from the tray under the music button that slides down out of it (`music_art.TAB`, set by `make_topbar.py`), the
production lines and the trade rows drawn by hand (`production_art.py`, `pl_`: the automatic translation had lost the
lines' boxes and left specks on the rows). Preview `build/preview_music.png`. **Not yet seen in game.**

**v0.11 (2026-10-18, night)** came before it (`docs/VERSIONS.md` has it in full): the top bar's factory
colours (military green, civilian orange), the decision plates 2 px taller (`layout.DEC_RAISE`), the logistics values
and bars higher, the music button the tray's framed left end (the author's mockup); the diplomacy and intel tabs' header
level with the flag and the names cut before the opinion box, the diplomacy tab's portrait in the politics screen's
arch, whole (`diplomacy_art.PORTRAIT_SCALE`), its pie a donut, its wells centred on the pie and the focus icon, the
focus button's corners (`layout_panels.DIPLO`); the side panels' own pictures in the mod but the army overview's and
the agency's (`make_panel_pictures.py`); the decisions tab (`decisions_art.py`, `dc_`; its events box and rows in the
light faces: `layout_panels.DECISION_FONTS`); the focus tree's filter icons centred (`layout_focus.FILTER_ICON`).
Proposals (not in the mod): the game's icons in the Deco style (`proposals_icons.py`, `art/proposals/icons/`).
**Not yet seen in game.**

**v0.10.4 (2026-10-18, evening)** came before it: the diplomacy panel's own pictures (`diplomacy_art.py`,
`dv_`; the author: "continuing to stylized the other screens in Deco style. One specific one is the diplomacy screen
... redraw the pictures ... the leader portrait stylized the same way others are"): the leader's frame an arched
opening in a chamfered gilt plate, as the leader events' and the army bar's; the flag's frame as the medallion's; the
politics block behind the pie and the ruling party, the pie's gilt ring, the national focus button (3 frames), its
progress frame, the national spirits band, the header strip, the country list's binding, the wells, the short window
header. The filter strip and the opinion box stay the game's (its icons are painted into them). Preview
`build/preview_diplomacy.png` (+ `_vanilla`). **Not yet seen in game.**

**v0.10.3 (2026-10-18, later)** came before it: the decision counts on plates shaped like the medallion's
shoulders, the corner by the seal cut off (the author: "The notification is still a dot, rather than the shape I
specified"; their outline of 2026-10-17 was the shoulder's shape, which v0.10.1 had read as a place for the game's
round badge): `layout.DEC_PLATE`, `DEC_CUT`, `GFX_valsora_deco_dec_count_left` / `_right`. **Not yet seen in game.**

**v0.10.2 (2026-10-18)** came before it, from the user's screenshots of v0.10.1 and their mockup of the flag
medallion: the medallion's frame stepped at the corners as the mockup draws it, the name centred on its ink (the game
centres the last letter's tracking too: `layout.NAME_SHIFT`); the experience badges centred at the buttons' feet, the
digits' y from the screenshot (`layout.XP_BADGE`); the factories military, naval, civilian; the faction card eleven
flags a row; the state panel's flag clear of its corner bracket; the events without corner brackets (a bracket in a
chamfered corner reads as a mistake: the double chamfered frame is the corner); the Release Nation window's text above
its checkboxes (`make_popups.py`, `popupwindow.gui`, the generators' first change to it); the state panel's resistance
and compliance in two rows in the claims band, their bars gilt wells (`layout_stateview.RES_*`, 'sv_res_*'). **Not yet seen in game.**

**v0.10.1 (2026-10-17, later)** came before it, from the user's look at v0.10 in game (screenshots, section
10): the loading pictures out of the mod again, kept for later (the loading screen draws the game's own; section 6,
Main menu), and the loading bar and tip, the battle plan bar and its pop-ups without corner brackets; game setup one
card wider for "Other countries", its details on one line, the ideology wheel as on the politics screen
(`make_setup.py`, the first `.gui` of v0.10's screens); the battle plan's glyphs centred by their ink; the top bar's
logistics in an 11 px value font; the decisions' count badges in the plate's shoulders beside the seal; the division
designer's combat width ring and the commanders' skill diamond centred on where the game draws them (measured on the
screenshots: the game rounds a centred line's start up, which the previews now do too); the fleet panel's ship types,
admiral's name and home base in fonts that fit (`make_mapviews.TEXTS`); the news story in `body_13` so it ends above
the page's rule, and the country and leader events' text boxes two lines taller. **Not yet seen in game.**

**v0.10 (2026-10-17)** came before it, from the user's "Please start applying the proposed changes to all the
UI screens" (`docs/SCREEN_INVENTORY.md` had suggested eight): pictures at the game's paths, sizes and frame counts, the
game's layouts kept (no `.gui` changed). The four loading screens from Valsora's map (`make_loading.py`, the proposal of
v0.9) with a gilt loading bar and tip; the scroll bars and sliders; the selected armies', fleets' and operatives'
badges; the battle plan toolbar; the land and naval battles; the diplomatic action windows, an emblem per action; game
setup; the window frames and popup headers the core skin had missed; the settings, the trade offer and other windows
seen now and then. Each screen is an art module (`*_art.py`, section 4) with a preview beside the game's. **Seen in
game** (2026-10-17): the user liked the logistics in the main bar and the commanders' card; what they found is v0.10.1.

**v0.9.1 (2026-10-16, later)** came before it, from the user's screenshots and `error.log` of v0.9 (section 10,
the README): the map's names back (the map font's texture had grown to 2048 x 2048 with the Vietnamese letters, past
what the game loads: section 6), dark ink in the typewriter fonts on the designers' ivory sheet (the game's `_inverted`
fonts are dark, not white), the doctrine tabs at the header's x (`format = "UPPER_LEFT"`, assumed), the faction
screen's long names whole, the LEADER tag centred, two rows of member flags (16), the seal's two badges equidistant;
and in the top bar, fuel, supply and convoys moved up into the strip as its last cell (the tray under it is gone, so
the alerts run on to the right-hand tray), the right-hand tray's edge 12 px clear of the music button, and the
production alert a gilt ring over its crown (it was a halo behind it that showed only in the gaps: the user's "odd
green bar"). **Not yet seen in game.** The user saw v0.9 in game (2026-10-16): the research and doctrine screens
"mostly look good", the faction flags "look amazing".

**v0.9 (2026-10-16, the night)**, before it, from the user's overnight list ("do 1 (though be prepared to
possibly revert it,) 2, 3 ..."): the research trees and the doctrine screen under the focus tree's notched header
(`make_research.py`), the four designers' and the commander pickers' pictures redrawn (`designer_art.py`), the faction's
members' flags on the politics screen, the hot-join window below the medallion, and a check that fails the build when
a game window at the top left would sit under the medallion (`medallion_check.py`). The restyled screens are one commit
of their own (`8dece16` in the Valsora repository), so they can be reverted alone. **Not yet seen in game.** What the
mockups have that the game doesn't let us build (section 12): the focus in progress in the focus tree's header, a
progress bar under a focus, a one-spirit card with its modifiers.

**v0.8.4 (2026-10-16)**, before it: the user's screenshots and `error.log` of v0.8.3 (section 10, the
README): the focus tree's title in its header (the game's own title; the scripted one sat in the tree's canvas), opaque
headers, deco fold arrows and count badges, the large tabs 4 px in from each side, the empty card's plus on the chest,
and the game's font bases; then, from the user's later messages, Vietnamese letters in every font (Plaija's names),
the small cut for any name that needs two lines under the flag, and the navy view below the medallion. The user has seen v0.8.3 in game (2026-10-16): the army bar "looks good". **v0.8.4 is not
yet seen.** **(in game)** so far: the main menu (its background, links and button row), the top bar (the right end
too, since v0.4.5), the politics screen (v0.4.7, v0.4.8), the side panels' notch and opening (v0.5, v0.5.1), the
events and the news page (v0.8.1), the army bar and the focus tree (v0.8.3).

The history, version by version, with what the user saw in game and what it taught, is `docs/HISTORY.md`; the
lessons that still hold are in section 6 (engine facts) and section 9 (pitfalls).

| Area | State |
|---|---|
| Core skin (window frames, tooltips, standard buttons, panel background, map font) | Done. Vanilla textures are replaced at their vanilla paths and sizes. |
| Icons (`tools/icons.py`) | The mockup's 24 px gilt line icons, with modern subjects for army, deployment, air and convoys. Sheet: `build/icon_sheet.png`. |
| Top bar (`interface/topbar.gui`) | Re-laid to the mockup. v0.4: **decisions** is the seal under the flag; **faction** moved into the crown row (first slot). v0.9.1: fuel, supply and convoys are the strip's last cell (three rows: icon, value, ratio bar), no tray under the strip; the crowns 4 px apart, the labels in `valsora_deco_label_tb` (tracked 1 px less) to make the room; the production alert a ring over its crown. v0.10.1: the logistics values in `valsora_deco_value_11` (the author: "maybe shrink the text on it just a little so it fits better"); the decisions' count badges in the medallion's shoulders either side of the seal (`layout.DEC_BADGES`; the plate's second step 4 px lower, `MED_STEPS`, to hold them). |
| Alerts row (`interface/alerts.gui`) | v0.3: moved below the band, under the menu buttons. v0.9.1: it runs on to the right-hand tray (26 a row). |
| Politics screen (`interface/countrypoliticsview.gui`) | v0.4: the Government mockup's layout (no Court panel), with scripted GUIs for what the game's screen lacks. v0.4.8: flush under the top bar, notched round the medallion; no description or law cards; sub-ideology; spirits beside popularity. |
| Other side panels (16: army, construction, decisions, deployment, diplomacy, intelligence, logistics, occupation, officer corps, production, research, trade, faction, faction setup, faction pings, market) | v0.5 (`make_panels.py`): flush under the top bar with the notch, deco header (gilt title right of the notch, close diamond, header buttons, rule), the politics body tile, content moved below the seal; the windows that open beside them flush too. Their insides keep the game's layout; shared pieces (tabs, sort buttons, headers, checkboxes, close, `tiled_bg`) are re-skinned. |
| State / province panel (`interface/countrystateview.gui`) | v0.4: the mockup's arrangement for the state part (flag + name header, stats row, slots, buildings); the province part keeps the game's positions. |
| Focus tree (`interface/nationalfocusview.gui`, `.gfx`) | v0.6 (the FocusTree mockup): flush under the band with the notch; header with the scripted title and subtitle, chips, search, zoom, close; scale-pattern canvas in a gilt frame; medallion + plate per focus state (unavailable, available, in progress, completed); halo, search glow, links, exclusive marks, continuous focus marks, legend. Focus icons untouched. |
| Superevent (Valsora's `valsora_superevent.gui`) | v0.6: drawn by the Valsora mod (`scripts/superevents_deco.py`) from the Superevent board when `DECO_UI` is on: a veil over the map, gilt frame, crest, title strip, framed picture with corner fans, quote, button, now-playing tab. |
| Main menu (`interface/frontendmainview.gui` + background) | v0.3; v0.4.5 fixed the invisible button row (a quoted `Orientation`). Background and social links **(in game)**. |
| Army bar (bottom: `leadergroups.gui`) | v0.7: textures at the game's paths and sizes (`gen_textures.py`, `lg_*`; numbers in `layout_armybar.py`): arched gilt frames over the portraits (jade when selected; an army group's with gilt fans), the plate behind a run of cards, play/stop chips, the battle plan's chevrons, the empty card; `make_leadergroups.py` moves the division counts onto the plaques (centred, `valsora_deco_value_17`); v0.8: the play / stop row on the card's centre line. Preview `build/preview_armybar.png`. |
| Map modes and minimap (bottom right: `mapmodes_interface.gui`, `minimap.gui`) | v0.5: textures only (layouts are the game's and Valsora's): lacquer column, line-icon medallions for land/air/naval/intel, the game's small icons and toggles recoloured in gilt, deco handle and ping buttons; the minimap's picture and frame in gilt by the Valsora mod (`scripts/minimap.py`, deco style). |
| Events (`eventwindow.gui`) | v0.7: the report and newspaper textures replaced at the game's paths (`ev_*`): lacquer card with a crest, gilt rails and a picture frame; a WORLD NEWS broadsheet; options as gilt-rimmed plates; `make_events.py` sets the mod's fonts (titles `title_18`, text and options `body_15`). v0.8: the options centred in the room beside the picture (`layout_events.py`), a Valsoran globe on the masthead. v0.8.1: the masthead VALSORAN (globe) STANDARD, the news page centred. v0.8.2: the card's crest a keystone (`crests.py`), options in `option_14` (three lines to a plate), the globe lit. v0.10.1: the news story in `body_13` (`layout_events.NEWS_TEXT_FONT`), ending above the page's rule (`NEWS_STORY_END`); the country and leader events' text boxes 16 and 24 lines. Preview `build/preview_events.png` (a country, a news and a leader event), `preview_events_news_before_after.png`. |
| Research trees, doctrine screen (`countrytechtreeview.gui`, `doctrines/doctrines_view.gui`) | v0.9 (`make_research.py`): flush under the band at the focus tree's x, the focus tree's notched header picture (`GFX_valsora_deco_nf_header`), a gilt title right of the notch, the game's folder tabs in the header hanging over the tree as the game's do, the close diamond; the trees, their pictures and every technology and doctrine are the game's. The research trees' file is Valsora's (2036's year labels): the Valsora build makes it again from its own copy (`scripts/deco_ui.py` REPLACES), as the politics screen. Preview `build/preview_research.png`, `preview_doctrines.png`. |
| Designers, commander pickers | v0.9 (`designer_art.py`, through `gen_textures.py`): the four designers' popup pictures (division, tank, plane, ship) and the commander and advisor pickers' window and cards (army, navy, captured) redrawn at the game's paths and sizes, their panels where the game's are (measured from its pictures): lacquer plates, recessed panels, an ivory ruled sheet under the statistics (dark text), parchment cards with a lacquer portrait well. Textures only. v0.10.1: the combat width's ring centred on the number (`designer_art.COMBAT_WIDTH`), the cards' skill on a dark diamond in a gilt rim centred on it (`skill_diamond`; the white number had stood on the tan). Preview `build/preview_designers.png` (+ `_zoom`). |
| Fonts | The mod's own (`gen_fonts.py`) on its own screens; v0.8: the game's 28 fonts redrawn in the deco faces at their paths (`game_fonts.py`), for everything else. Preview `build/preview_game_fonts.png` (needs the game's font textures: section 7). |
| Loading screens (`load_screen.gui`) | v0.10: four pictures from Valsora's map (`make_loading.py`, by hand), listed after the menu's; the loading bar, tip and progress bar in gilt (`ld_`). v0.10.1: the pictures out again (the loading screen draws the game's own, not our list: section 6), kept for later; the bar and tip without corner brackets. Preview `build/preview_loading.png`. |
| Scroll bars and sliders (`core.gui`) | v0.10: arrows, a diamond thumb, tracks, backdrops and the value slider (`sc_`); the settings' sliders (`popup_art.py`). |
| Selected armies, fleets, operatives, air wings (`unitview.gui`, `naviesview.gui`, `operativeleader.gui`, `airselectionview.gui`) | v0.8.2: moved below the medallion (`make_mapviews.py`); v0.10: their badges, plaques, frames and buttons redrawn (`mapview_art.py`, `mv_`); v0.10.1: the fleet panel's ship type and admiral's name in `Main_14_bold` (the name in two lines inside its frame), the home base in `hoi_16mbs` (`make_mapviews.TEXTS`). Previews `build/preview_mapviews.png`, `preview_navy.png`. |
| Battle plan toolbar (`battleplantools.gui`) | v0.10 (`battleplan_art.py`, `bp_`): the bar's wells, the pop-ups with legs to their button, the order and setting buttons with the game's glyphs in gilt. v0.10.1: no corner brackets (they stuck out past the chamfers), every glyph centred in its well by its own ink (`battleplan_art.centred`), a setting's lit frame its plate alone. Preview `build/preview_battleplan.png`. |
| Land and naval battles (`landcombat.gui`, `navalcombat.gui`) | v0.10 (`combat_art.py`, `cb_`): the battle window, frames, bars, cards, the tactics list; the naval battle's picture with an ivory plotting sheet. Previews `build/preview_landcombat.png`, `preview_navalcombat.png`. |
| Diplomacy panel's own pictures (`countrydiplomacyview.gui`) | v0.10.4 (`diplomacy_art.py`, `dv_`): the leader's arched frame, the flag's frame, the politics block and the pie's ring (`pol_piechart_overlay`, also the game's elsewhere), the national focus button and its progress frame, the spirits band, the header strip, the list binding, the unity well, the 203 px text well, the short window header. The filter strip and the opinion box stay the game's (icons painted in). Preview `build/preview_diplomacy.png`. |
| Diplomatic action windows (`countrydiplomacyview.gui`, `factions/faction_popup.gui`, `operative.gui`) | v0.10 (`diplo_art.py`, `dp_`): 22 pictures and their pieces, a header with a gilt line emblem per action at both ends. Preview `build/preview_diplo.png`. |
| Game setup (`frontendgamesetupview.gui`) | v0.10 (`setup_art.py`, `gs_`): the country selection, the start's window, the details panel, the cards, the difficulty and Start buttons, the map screen's bars. v0.10.1 (`make_setup.py`, the first `.gui` of v0.10's screens): the country selection 150 px wider for a ninth card, the details' emblem, wheel and spirits spaced on one line and the wheel in the politics screen's style. Preview `build/preview_setup.png`. |
| Popups and windows of one picture (`popupwindow.gui`, `worldtensionwindowpopup.gui`, `tutorialscreen.gui`, `settings.gui`, the trade offer, the variant designer, the agency, insignia, air missions, the naval region) | v0.10 (`window_art.py`, `wf_`; `popup_art.py`, `pp_`): frames with a header band and title plate, roundels, footer plates; the popups' header strips and the war medallion. Previews `build/preview_windows.png`, `preview_popups.png`. |
| Everything else (the panels' own pictures ...) | The core skin. Proposals for the panels' pictures (not in the mod) in `art/proposals/`; what is left is in `docs/SCREEN_INVENTORY.md`. |
