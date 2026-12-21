# Keeper of the Hollow: backlog

Updated 2026-12-16 with 3D v0.39.0 Shards fly home (a 15 second cut scene for each shard, replays in More > Story). Earlier the same day BC reported the woods run smooth on his phone with v0.38.0.

## Done

- v0.26.0 Journal hints and a warm lantern (2026-12-03, kit 1.28.0): a one-line hint for all 156 finds (night finds name their night), the Journal hint strip with tap, click, drag and D-pad, the pinned find's hint on the Map, the lantern warming near a find you can take right now with a soft halo, and the Lantern hints setting (on). Item 35, part 2.

- v0.27.0 The night wanderer (2026-12-04, kit 1.28.0): Tansy, a Thimblefolk wanderer with a staff and a pack, stands at a new spot in Home Meadows each night in a 9-night cycle (all 8 spots, one twice, never the same spot two nights running, every spot meets all four kinds of night). She talks about tonight's kind, gives one lead a night to an unfound find by its hint and pins it, and says goodnight. Item 35, part 3. Item 35 is done.

- v0.28.0 The Autumn Woods (2026-12-04, kit 1.28.0): the Autumn Woods open with Home Meadows: 36 more finds, Juniper, Wren and Hazel, and Grandmother Owl with her three riddles for the second shard. The river stays a wall: the mended bridge and the log tunnel after it are the only ways over. The shovel stays in the West Field and any second full set gives the Lantern, for good. Grandmother Owl is dressed as an owl with her own portrait. Juniper and Wren no longer promise the gate or the boat. Counts use the open lands only. Item 36.

- v0.29.0 Dressing the woods (2026-12-04, kit 1.28.0): 12 lamp posts along the Autumn Woods' paths, the woods' own song "Wooden Inn" (BC's pick, CC0, used as is, override 6), Tansy in 4 woods spots (12 in all, a 13-night cycle once the bridge is mended), a new set "Autumn Night Wonders" (Moon Leaf, Dewy Web, Leaf Boat, Ember Berry, one per kind of night), woods fireflies and mist, moths at every post. Item 36 is done.

- v0.30.0 More room (2026-12-04, kit 1.28.0): BC's call, the areas felt cramped. Outdoor tiles go from 2 m to 3 m, so every place stands where it stood but the land is about 2.25 times bigger. Models, Act reach, jump, glide, walk speed and ground heights keep their size. Old saves land on the same tile. Lamp reach, firefly clouds, mist, step planks, signposts and the bridge mend radius follow the tiles. The longest common walk is 28 s (Lamplight Glade to the bridge). Next: Wild ground fills the new space.
- v0.31.0 Wild ground (2026-12-05, kit 1.28.0): fills the new space from idea 00a. Swaying grass on open ground in Home Meadows and dry tufts with fallen leaves on the Autumn Woods' floor, thicker by the paths. Leaves fall round the keeper in the woods. 27 pieces of lived-in clutter in Home Meadows and 28 in the woods: fallen logs, mushroom rings, firewood by the cabin and the campfires, crates by the garden, lanterns on fence posts and stumps. 4 more benches a land at views, and sitting faces the view. A giant crooked tree hung with lanterns is the woods' lit landmark. Reduce motion stills the grass and the falling leaves. +7 to +17 draw calls at the six v0.30.0 spots.
- v0.35.0 Twice the ground (2026-12-06, kit 1.29.0): BC said the lands still felt small and picked "twice the ground". Outdoor tiles go from 3 m to 4.25 m, so every place stands where it stood but each land covers about twice the ground and walks are about 1.4 times longer. Models, Act reach, jump, glide, walk speed and ground heights keep their size. The rooms and the caves keep their tiles. Four trees or bushes stand on a wooded tile (two before) and grass is twice as thick a tile, so the woods look as dense as before. The cabin and the museum stand toward the front of their plots so their doors stay on the path. Saves are version 3: an old save lands on the same tile. Item 50.
- v0.36.0 The opening flight (2026-12-07, kit 1.29.0): BC's picks. A new game opens on a 60 second camera flight over the real Hollow at night in place of the story pages you clicked through: the Waylight's frame lit gold on Hollow Mountain, the Long Night storm with rain and soft lightning, ten gold shards bursting from the frame and flying over the valley, the Old Well, then down to the keeper. The story shows as seven short captions. Music only: the title track carries on, with wind and rain. A Skip button at the bottom right, B, Esc, Menu, View and the phone's Back skip it at once. A and taps do not. The welcome follows on a new game. Menu > More > Story plays it again. Nothing is saved. Item 49.
- v0.39.0 Shards fly home (2026-12-16, kit 1.31.0): BC picked "Cut scene per shard" (item 7), then "Shard flies home" and "Replay in More > Story". Once a guardian's give line closes, a 15 second scene plays in three shots: the shard rises out of the guardian beside the keeper, it flies off toward Hollow Mountain (a cave shard bursts out of the cave mouth at night), and it sets into the iron frame on the summit as one more pane lights gold with a soft chime. One caption a shot, Skip and pause like the opening. The shard slip and the boon slip show after it. More > Story lists the opening and each shard won, outdoors only. The opening now shares its caption, Skip and pause shell with the shard scenes (`scripts/cine.gd`).
- v0.38.0 Lighter woods (2026-12-15, kit 1.31.0): BC picked "Phone frame rate" (item 53), "Simple far trees" and "Simple shadow shapes". Trees within about 60 m look as before. Past 90 m from their batch's middle they turn into simple shapes of 21 to 23 triangles in the model's own colours, out to 250 m in the fog. Their moon shadow comes from the simple shape. Bushes and rocks stop past 90 m. Tree batches are 42 m (84 m before). With the Far and wide camera on BC's PC: the Old Woods 1,300,756 to 313,499 triangles a frame, the north 814,954 to 261,254, the Autumn Woods 1,002,057 to 199,717, the South Green 253,292 to 142,264, 79 to 166 draw calls. The measuring tool `night_shot.gd` ends the opening flight again (it measured the flight since v0.36.0).
- v0.37.2 Far and wide for all (2026-12-15, kit 1.31.0): BC said the game still started on Diorama. v0.37.1 kept every saved camera, and Settings saves every value on any change, so a player who changed anything from v0.24.0 to v0.37.0 had Diorama saved without picking it. Now a saved Diorama moves to Far and wide once, on the first start of v0.37.2. Close and low stays. A Diorama pick made after that is kept. The camera check had its own Diorama default and failed on v0.37.1. It now builds the Camera row like the game.
- v0.37.1 Far and wide first (2026-12-08, kit 1.29.0): BC asked for the Far and wide camera by default instead of Diorama. A new player starts on Far and wide. A player who already picked a camera keeps it. Shipped with no test run, by BC's choice ("no testing needed").
- v0.37.0 Twice the ground, again (2026-12-07, kit 1.29.0): BC said "the world needs to be 2x size again" and picked "Twice the ground" as in v0.35.0. Outdoor tiles go from 4.25 m to 6 m, so every place stands where it stood but each land covers about twice the ground and walks are about 1.4 times longer. Models, Act reach, jump, glide, walk speed and ground heights keep their size. The rooms and the caves keep their tiles. Old saves land on the same tile (save version 4). Also the Skip plus Esc fix from item 51 d.
- v0.34.0 Shards that matter (2026-12-06, kit 1.29.0): BC picked "light plus a helper", "one line per shard each" and "new names, run on shards". Each shard won gives a small helper and lights something you can see. The Pond King: finds you have not found glint within 8 m, and lily buds glow on the pond. Grandmother Owl: the glider sinks 12 percent slower, and gold motes ring her perch. The Hush: your lantern reaches 30 percent further, and violet glow stones mark the way from the cave mouth. The Old One: you swim faster, and the Deep Cave lake glows near it. The Waylight's iron frame stands on the summit of Hollow Mountain with ten panes, one lit gold per shard. Mira, Tom, Pip, Juniper, Wren, Hazel and Bram each say a new line for every shard (28 lines). The Journal shows the Waylight chapter (The Call, First Shard, Half Lit, The Long Climb) and Anna's trail on its own line. No new real lights. Item 5 in part.
- v0.33.0 The Hollow Caves, part 2 (2026-12-06, kit 1.29.0): the caves are dressed. BC picked "lanterns up, crystals down": 12 miners' lanterns on timber posts in the Cave and 10 glowing crystal clusters in the Deep Cave, in one light budget with the village posts and both cave guardians. Six dressed nooks, each with a seat and a line: Bram's camp, the crystal ring and the mushroom hollow in the Cave, the lake landing with its jetty, the old workings and the glow worm nook in the Deep Cave. The cave song is "Crystal Cave" by cynicmusic (CC0, BC's pick from three), used as downloaded and played 5 dB down. New checks: cave_lamps_check, nooks_check, cave_song_check.
- v0.32.0 The Hollow Caves, part 1 (2026-12-05, kit 1.28.0): BC picked "both caves now". The Cave and the Deep Cave open with Home Meadows and the Autumn Woods: 20 more finds (134 in all), Bram's rope ladder after three different Cave Crystals, the Hush (shard 3, the Lantern and three crystals) and the Old One (shard 4, five echoes) in either order. The Hush is a small hooded violet glow and the Old One a huge pale blind fish in the Deep Cave lake, each with one light and a portrait. The caves keep 2 m tiles. The Explorer stamp needs both caves (a stamp you have stays). No night weather underground and the nightfall note waits until you are outside. The land guardians face south toward the camera. Neighbors with news lists open lands only. Lamps, music and walk-in spots wait for v0.33.0.
- v0.29.1 Loose ends (2026-12-04, kit 1.28.0): the code and test lines of open items 37 to 42. The welcome waits for the story and any panel, the well no longer reaches Mira's strip, Tansy waits while you talk or stand on her next spot, her staff follows her hand, Go to Tansy lands on dry ground and hides with her land, the Map counts tonight's finds only, the Pond King and the owl show portraits on their give lines, Juniper's chapter 4 line waits for the peaks, Anna's stones name the closed lands, the Journal hides closed-land cells, the stamp Explorer counts open lands, the West Field rock gets a six-sided cap, four lamp posts moved, the night look works with only the woods on, `_rim()` shares its mesh and materials, songs load late. Every browser suite has its own port. The device, sound and end-to-end lines move to item 43.

### Judgment calls in v0.37.0 (for BC)

1. Tiles are 6 m. Each land covers 1.993 times the ground of v0.36.0, and the straight line from the start to the museum is 183 m (130 m before).
2. Eight trees or bushes a wooded tile, so the woods stay as thick (4.5 square metres each). Eight make no square grid, so they stand on a slanted grid that repeats every tile, 2.12 m to the nearest before their small random shift. That shift is at most 0.2 m each way, and every plant stays 0.38 m (its trunk solid) inside its own tile, so no trunk reaches a path, water or steps next door and two trunks stand at least 1.55 m apart (1.61 m is the closest pair in the land). That leaves 0.79 m between their solids, so the keeper (0.72 m across) fits between any two. The overworld holds 6,556 (3,278 before) and 6,286 solid shapes (3,348). In the deep woods the frame draws 1.27 to 1.35 times the triangles of v0.36.0 at the same tile (1.10 to 1.48 million at tile 16, 4, 0.73 to 0.93 million at tile 50, 4) with fewer draw calls (99 to 88, 122 to 84). Desktop frame time is the same. A frame rate check on a phone and the Retroid is still open.
3. Grass is four times the 3 m counts a tile, the same per square metre (44,997 tufts, 22,204 before). The grass and clutter blocks keep their size in metres (grass 7 tiles, 42 m, clutter 14 tiles, 84 m, from `Wild.GRASS_BLOCK_M` and `PROP_BLOCK_M`), so grass shows for sure out to 40 m and clutter to 51 m, as before. The caves keep their 20 tile clutter blocks. The land now holds 112 grass blocks (63 before), so the cap in `wild_check` and `size_check` grows with the ground: 80 times (T / 4.25) squared, 160. Per frame about as many draw as before. `size_check` counts the grass blocks in range of the keeper's camera at three tiles: the Diorama camera at its default distance (11.7 m, 50 degrees down), and a block counts when its middle is within the 70 m grass range, as the renderer decides. It counts v0.36.0 by the same sum with 4.25 m tiles and 10 tile blocks. v0.36.0 then now: 5 then 5 at tile 16, 4. 9 then 6 at tile 50, 4. 6 then 8 at tile 21, 40. The check allows v0.36.0 plus 2 at most. Draw calls in night_shot, v0.36.0 then now: 119 then 90, 112 then 79, 193 then 137.
4. The cabin and the museum stand toward the front of their plots as before, the doors next to the path. Behind each is now about 14 m of open ground.
5. Lamp posts light from 90 m outdoors (15 tiles, as before). Underground it stays 45 m.
6. Hollow Mountain's trail is gentler again. It still takes 13 tiles, but its steepest piece goes from 34 to 25 degrees. The reach and access reports match v0.36.0 tile for tile.
7. Firefly clouds hold 24 fireflies each over 10.4 m each way (768 on a firefly night, 640 before). Mist sheets and their ring grow with the tiles as in v0.35.0.
8. Step planks: 10 a tile, so they run 0.3 m past each tile edge (0.19 m before).
9. The opening flight is unchanged. Its camera points stand off the frame and the Old Well in metres, so the shots frame them as before. The frame and the well are now 103 m apart (73 m before), so the first shot sees the frame smaller, and the shards land in the upper meadow (42 to 72 m from the frame), short of the well.
10. Two checks follow the tiles: `dress_check` (Ember Berry stands 4.24 m from its firefly cloud's middle, under 0.75 tile) and `slope_check` (reports 4.25 m tiles too).
11. Six browser suites stand at the same metres as in v0.36.0 near the well, the hen, the museum door and the fishing bank (`web_v02`, `web_v11`, `web_v11_1`, `web_v12`, `web_v12_village`, `web_v18`). The hen spot is 1.8 m, not v0.36.0's 2.55 m, which was 0.05 m inside the Act reach.
12. The Skip plus Esc fix (item 51 d): after the opening flight ends, B, Esc, Menu, View and Back do nothing for 500 ms or 8 frames, whichever is longer, and never more than 1.5 s (the review asked for the cap: at 1 fps 8 frames would be 8 s).
13. `patch_check` lets Tansy's drop land on a diagonal tile (up to 9 m on 6 m tiles), since `wander_drop()` tries them by design. Its earlier flakes on the pond spot came from this.
14. `web_v11`'s trail step check counts rows of `ceil(T / 0.66)` planks (10 on 6 m tiles). Its old rows-of-three rule dates from 2 m tiles and has been wrong since v0.30.0.
15. BC gave two hours to finish (2026-12-07), so the fake player ran for 30 minutes on what is new, not a full run.

### Judgment calls in v0.36.0 (for BC)

1. Focus loss holds the flight and shows "Paused. Press A to go on" (Tap or E by device). It does not open the Menu row, since the HUD is hidden while it plays. Any press, tap or click goes on. B, Esc, Menu and View still skip.
2. There is no rain recording in the game, so the rain hiss is a 2 second soft noise loop made in code (no new file). The wind is the game's own wind bed. Both play at the Ambience volume.
3. Each cut between shots 1 to 6 dips to dark for about 0.7 s. Shot 6 flows straight into shot 7, the blend down to the keeper.
4. The clock and play time stop while it plays, so the night and the garden wait for it.
5. While it plays the lamp posts near its camera light, one fewer than usual (3 of 4), so the frame's one warm light stays inside the lamp budget.
6. The ten shards fan out from the frame 42 to 72 m toward the Old Well, always over Home Meadows, and fade as they land. They leave nothing in the world.
7. The well shots show six twinkling glints on the water inside the well. The well's own water stays tied to the well waking, as before.
8. Photo mode, the Journal, the Map and the Menu row do nothing while it plays. The Skip button shows Esc on keys, B on a controller and Tap on touch.
9. Reduce motion: no lightning, no shard trails, still glints and calmer rain. The camera keeps its slow pace. Battery saver or a Picture below full: half the rain drops.
10. The old story talk stays in the code (`hud.tell_story()`, `Story.CARDS`) for `patch_check` and a test hook. No player path reaches it now.
11. Upright, the caption sits above the Skip button. Sideways it sits at the bottom middle with the button to its right.
12. The moon and the stars follow whichever camera is on, so they show in the flight too.
13. Beyond the brief: `web_v24`, `web_v25` and `web_pad` also checked the old opening talk, so their first checks now check the flight (A does not skip, B skips to the welcome, no photo mode or nightfall note over it).
14. Menu > More > Story plays the flight only outdoors in Home Meadows or the Autumn Woods (the overworld), where its sky and light are the land's own. In the cabin, the museum or a cave it says "Step outside to watch the story." and nothing else changes. A new game always starts outdoors, so its flight always plays.
15. After the fake player: `intro` is set only when the welcome shows after the flight. A game closed mid flight with no finds plays the flight again next time. An old save with no finds and no `intro` also gets the flight and the welcome now, in place of the one-line note.
16. After the fake player: B, Esc, Menu, View and the phone's Back do nothing for 300 ms and 3 frames after the flight ends, so one skip opens no menu. On a very slow device that can last 1.5 to 3 seconds.
17. After the fake player: a click or tap on Skip skips at once, also while the flight is held after focus loss.
18. BC chose to ship with the Skip and Esc bug noted (item 51 d).

### Judgment calls in v0.35.0 (for BC)

1. Tiles are 4.25 m, not 4.24. It keeps the maths exact. Each land covers 2.007 times the ground.
2. Four trees or bushes a wooded tile, so the woods are as thick as before. The deep woods draw about 1.6 times the triangles. Draw calls fall. A frame rate check on a phone and the Retroid is still open.
3. Grass is twice as thick a tile, the same per square metre. It shows for sure out to about 40 m from the camera, where it was about 49 m.
4. The cabin and the museum stand toward the front of their plots, as far from the path as before. Behind each is about 7 m of open ground.
5. Lamp posts light from 63.75 m outdoors (15 tiles, as before). Underground it stays 45 m, since the caves kept their tiles.
6. Hollow Mountain's trail is gentler. It still takes 13 tiles, but each is longer, so its steepest piece goes from 43 to 34 degrees.
7. The owl's glider boon still never reaches a ladder-only top. The gaps grew, so the margins are bigger.

### Judgment calls in v0.34.0 (for BC)

1. The owl's glider boon is 12 percent less sink, not about 25. At 25 percent a glide from Hollow Mountain reached the Old watchtower's top, a place only its ladder should reach. 15 percent left a margin of only 0.4 m.
2. A boon belongs to its guardian, not to the shard count. Winning the Old One first gives faster swimming. The iron frame and the chapters count shards.
3. The glint can show a hidden find from 8 m, before you would normally see it at about 4 m. Dig finds glint before you have the shovel. Trees and walls between you and a find stop its glint.
4. The 28 neighbor lines are new writing. Each neighbor has one line per guardian, said once after that guardian's shard. A line only names a boon or light that is really there. Please read a few.
5. A shard line comes before the neighbor's waiting Anna's trail lines. An old save that already holds four shards hears up to four shard lines from each neighbor first. The order of the old lines never changes.
6. Anna's trail still drives what neighbors say. The Journal shows it on its own line under the Waylight chapter.
7. The Long Climb comes when every guardian in a land switched on has given its shard (four today).
8. The lily buds float on the pond's south water, toward the Pond King. He stands about 36 m south of the pond on dry land.
9. The iron frame stands 6 m north of the summit flag. Nothing happens when you use it yet. It waits for the relighting.
10. The Boon slip shows once, after the guardian's give line closes. Loading or quitting before it closes skips the slip. The Journal still names the boon.

### Judgment calls in v0.33.0 (for BC)

1. A nook piece keeps 1.5 m from a cave lamp, not 4 m. A lamp is scenery that lights a nook. Finds and things you use keep the full 4 m.
2. The six nook lines are new writing. Two were rewritten after the review: Bram's bedroll is laid out, and the lake water laps "slow and easy". Please read all six on the seats.
3. A guardian keeps its light while you stand within 6 m of its talk spot, whatever lamps are nearer.
4. The caves always play Crystal Cave. The Music setting's one-song choice still applies outdoors only, as before. Crystal Cave is last in that list.
5. Crystal Cave plays 5 dB down, measured by RMS against the other songs. BC agreed override row 7 (G5.28) on 2026-12-06.
6. Every seat's solid part is now 0.4 m deep, the wooden benches outdoors too, so a sitting keeper never overlaps it.
7. The water beside the jetty is waist deep. You wade there. A swimmer cannot climb onto the deck and walks out at the shore.
8. The glowing crystals and mushroom caps do not fade when they stand between the camera and the keeper, so the two rings open to the south.
9. Near a cave seat the auto camera pulls back as at any bench.

### Judgment calls in v0.32.0 (for BC)

1. The caves keep 2 m tiles (`T_CAVE`). On 3 m tiles the tunnels read as wide empty floors. Saves made in a cave load on the same spot.
2. Either cave guardian may come first. The shard number counts shards won, so the Old One can give "3 of 10" before the Hush. No line names a guardian not yet met.
3. The Hush, the Pond King, Grandmother Owl and the lizard now face south (+Z), toward the default camera. Their spots did not move. Old Rime already faced south.
4. The Old One lies about 2.4 m off the bank nearest the ladder's foot, facing its talk tile. Its spot can never be the ladder tile.
5. A nightfall note held underground is dropped if that night ends before you come out.
6. Chapters still run on echoes, the well, the truth and the book. Shards 3 and 4 add princess lines, not a chapter.
7. Tester tools > Go to a place keeps "The Cave" at the outside signpost and adds "Inside the Cave" and "Deep Cave".
8. The game page and the Game Shelf card now name the Hollow Caves (added at the ship, 2026-12-06). The page lead adds the caves. Things to do counts eight neighbors with two more to come and gains a line on Bram's ladder, the Hush and the Old One. The old line said the caves open in later updates. The wording is new, please read it.

### Judgment calls in v0.31.0 (for BC)

1. Every clutter piece keeps 4 m plus its own size from anything you use or find and from all 12 Tansy spots. So the firewood stands about 6 m from the cabin wall and the garden crate about 8 m from the garden.
2. Grass keeps only 1 m clear of things, or every find would sit in a bare patch that gives it away.
3. Clutter is baked into one mesh per block of 20 tiles. Grass uses one MultiMesh per block of 10 tiles. Grass casts no shadow and draws out to 70 m.
4. The clutter tiles are fixed in the data, picked by a planning script near the spots in the brief.
5. The 8 new bench lines are new writing. Please read them on the benches.
6. The crooked tree stands at tile (92, 36), 7.8 tiles from the woods' heart: the nearest spot 4 m clear of everything. Its one real light shares the 4 light budget with the posts.
7. Home Meadows keeps the Old Well as its lit landmark.
8. Mushroom rings are not solid. Logs, firewood, crates, lantern posts, stumps and the tree are.
9. Wild ground adds about 0.3 to 0.5 s to the load on BC's PC.

### Judgment calls in v0.30.0 (for BC)

1. The cabin room and the museum hall keep 2 m tiles. At 3 m the cabin room would be 48 by 30 m and its wall frames would float.
2. Trees and bushes stand two per wooded tile, about 2.1 m apart, so the woods look as thick. Rocks and crystals stay one per tile.
3. Signpost discovery (3 tiles) and the bridge mend radius (4.5 tiles) grow with the tiles. Act reach does not.
4. Mist sheets and firefly clouds are 1.5 times wider at the same density, so they cover the same tiles.
5. Lamp reach grows from 30 m to 45 m, so the same posts light around the keeper.
6. The new space is plain grass for now. Wild ground (next) fills it.
7. Saves are now version 2. An older build refuses a version 2 save as newer, so a phone with 0.29.1 cannot open a slot saved by 0.30.0.
8. Fireflies: 17 per cloud (was 14) in clouds 1.5 times wider, about 544 on a firefly night (was 448).
9. No tree, bush or rock stands in a walkway: the rope bridge, the step planks, the bridge deck and the ground before each log mouth (`world._in_walkway()`). Three things went, all by the rope bridge. Rocks count too.
10. Hollow Mountain's ledges could already be walked straight up at 2 m tiles. The new slope check confirms 3 m tiles change nothing.

### Judgment calls in v0.29.1 (for BC)

1. Tansy waits for any talk, not only her own.
2. Anna's closed-stones line shows when you read a stone and on the Journal stones line.
3. A land counts as visited once the keeper stands on its ground, not on the title card.
4. Juniper's closed chapter 4 line is new wording.
5. The lamp post at (46,12) moved 3 tiles to the crossing at (49,15). Nothing closer stood 4 m clear, so the clearing has no post of its own now.
6. The rock pillar's top widened from 2.0 to 2.3 m to carry the six-sided cap. The secret chest moved in to (1.1, -1.1).
7. With Home Meadows off the moon never shows on the water.
8. The old picture story cards are no longer used, so `web_v12` checks the story's text, narrator and box only.
9. Loading a save with the keeper on Tansy's spot moves the keeper to a free tile beside her.
10. Old v0.29.0 lines said five posts stood too close. They were five entries on four posts, and all four moved.

### Judgment calls in v0.29.0 (for BC)

1. The woods' dressing lives in its own file, `data/autumn.json`.
2. Lamp post spots, Tansy's 4 woods spots and their names, and the 4 new finds' spots, names and hints were chosen by the builders.
3. Before the bridge is mended, Tansy keeps her 8 meadow spots and leads only to finds on that side. When the bridge mends, she can move to a new spot in the middle of that night.
4. Before the bridge, once only woods finds are left, Any leads? gives her "you have found everything" line.
5. Ember Berry's hint names the top of Amber Beach's west end. Leaf Boat sits by the river, since the woods have no stream.
6. Wooden Inn loops with a hard cut and is not level-matched (BC's choice).
7. Five older Home Meadows posts stand closer than 4 m to a thing, the worst 1.4 m. Left as they were.
8. `web_v16` now stands at the well's act spot with the net in the bag, so Act reaches Elowen and not the net (BC asked for the suite fix).

### Judgment calls in v0.28.0 (for BC)

1. Grandmother Owl: the first portrait of the plain stand-in read as a blob, so she got a face, gold eyes, a beak, short tufts, a speckled chest and folded wings, still built in code. Her portrait is head and shoulders.
2. The autumn set no longer gives the Lantern. Only a second full set does. A first set of leaves gives the Trail Boots only.
3. Juniper and Wren: while their lands are off, their asks and thanks say the gate will open in time and the boat needs work. Their own lines come back when those lands open.
4. The closed lines end in "Not yet." or fit each place, in place of "Home Meadows first".
5. Her new line after the shard: "I have nothing more to trade, small one."
6. Map travel to a woods signpost works once that signpost is found on foot.
7. The river wall stands 50 m high, above every updraft and peak.
8. Ada's set count counts sets with at least one find in an open land. Sets split with a closed land count but cannot finish yet.
9. The Journal still draws a cell for every find in a set, including finds in closed lands. Only the counts changed.
10. The cairn line says "every high place open so far" while some cairns are in closed lands.
11. `web_v04` checks the summit camera against flat ground (1.3 times) in place of a fixed 21 m (BC asked for the suite fix).

### Judgment calls in v0.27.0 (for BC)

1. Spot order (BC, 2026-12-04): a 9-night cycle. The fourth spot of the slot's shuffle plays twice, as night 9.
2. Her model is Pip's, recoloured with a slate-blue hooded cape, a lavender tunic and honey hair. Every KayKit base is in use. She may read as Pip from far away.
3. Leads can be photo finds, dig finds before the shovel and bugs before the net. The hint does not say a tool is needed.
4. Any leads? replaces your own Journal pin with hers.
5. Asking again repeats the same lead word for word.
6. A name label floats over her, like the neighbors. No map marker.
7. She stands in Home Meadows every night, all night. Dawn is not built yet.
8. The staff follows her left hand bone each frame. It trails the hand by one frame and its ribbon faces one fixed way.
9. The farewell is picked by the day, so in one slot each kind of night keeps the same farewell.

### Judgment calls in v0.26.0 (for BC)

1. Hints point to a place or a way, never the exact tile.
2. After a drag that starts on a find, the strip shows that find. Nothing is pinned.
3. Entering the cabin with a warm lantern lets it cool over about one second.
4. The halo can hide behind the keeper, so it never shows through trees.
5. The halo hides while swimming, sitting or climbing.
6. The Journal keeps its scroll between openings.

- v0.25.0 Night kinds (2026-12-03, kit 1.28.0): four kinds of night (clear moon, mist, light rain, firefly night), one per 10 minute night in a per-slot order that starts with the moon and brings every kind back within four nights. Silver moonlight and the moon on nearby water, low mist sheets, rain all night on rain nights (the rain timer is gone), more fireflies. A nightfall note and the Map line. Night Wonders: eight finds that show only on their own kind of night (Home Meadows 58 to 66). Item 35, part 1.

### Judgment calls in v0.25.0 (for BC)

1. Diorama never shows the sky, so the moon night shows as silver light and the moon on the water. The moon and stars show from the low camera.
2. The silver look lowers the colour of the whole picture on moon nights.
3. The moon on the water lies along the camera's view.
4. The two older rain finds show only on rain nights now (one night in four, all night).
5. One Journal hint for all eight new finds until v0.26.0.
6. Moon Pebble, not Moonstone (the Deep Cave has a Moonstone).
7. Mist lies flat over the ground.

- v0.24.0 Mend the meadow (2026-12-03, kit 1.28.0): the Old Well as an open stone well with a broken frame until mended, Mira moved 6 m from the well (29, 30), the prompt hides during talks (30), the opening story bug with photo mode, see-through trees, bushes and rocks on the camera line (27), three cameras with Diorama the default (22), the West Field rock, the lookout trunk and crown, edges on all three ladder tops (31, 32, 33), a solid deck on the mended bridge (34). The game page promises only what is open.

### Judgment calls in v0.24.0 (for BC)

1. Ladder tops: a walk stops at the edge, a jump clears it.
2. Mira at 6 m, not 3 m, so the prompts stop overlapping.
3. A thin strip near Mira can still flip while an echo waits at the well.
4. Everything on the camera line fades, bushes and pumpkins too.
5. The well is built in code. No fitting CC0 model.
6. The bridge rope is solid.
7. Short notes also hide the prompt.
8. The game page names only Home Meadows and the first shard.

- v0.23.0 (2026-11-20): kit move (kit 1.22.0, kit rule 3). Story chapters and neighbor news order on kit K4 story, photo mode on kit K10 with four filters (Warm, Cool, Black and white, Old photo). Old photos move to the kit names. New `tests/kit_check.gd`.

- v0.22.0 (2026-11-19): the opening story in the storybook speech box (BC's sweep pick). Godot 4.7.2 (G6.19), G6.20 (no 60 cap, 120 physics steps, feel check `-- --feel`, Show frame rate in Tester tools), kit 1.17.1 (full screen by default in the browser, G5.11), G6.21 wide check ok.

- v0.21.2 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Cinzel Decorative (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.21.1 (2026-11-18): the owl hoot is gone (item 26, asked for by BC on 2026-11-16). Frogs by the pond still croak. `audio/owl.wav` stays on disk and out of play. `web_v16` checks the owl count stays at 0 and now starts past the start screen.

### Judgment calls in v0.21.1 (confirmed by BC 2026-11-19)

1. Frogs stay. BC can ask for them to go too.
2. The Game Shelf picture stays as BC picked it. Only the version and Updated stamp changed.
3. Version 0.21.1, a patch (G6.11).

- v0.21.0 (Release 8, kit 1.13.0, 2026-11-18): Back at the top left of the Journal, the Map, More, How to play, the photo album and the pick lists (asked for by BC, G5.30). Plays fully upright and sideways (asked for by BC, G6.18): the kit ScreenFit in place of the old 30 percent upright size, the camera keeps its side-to-side view upright with a slightly wider lens, the Menu book stacks its two pages. The start screen plays its own title track, "Dreams Become Real", and fades into the land's music (asked for by BC, G5.21). `tests/orient_test.py` and `tests/look_shot.gd`.

### Judgment calls in v0.21.0 (confirmed by BC 2026-11-19)

1. More's "Back to the game" became Back at the top left, like every other panel.
2. Upright, the camera uses each style's lens times 1.15 as its side-to-side view (`Game.PORTRAIT_FOV_K`). BC to judge on a phone.
3. Upright, the Menu book stacks its list over its preview page. It draws over the speech box.
4. The Menu button and the find counter fade under a full screen panel.
5. ScreenFit replaces the old 30 percent upright size. Text size in Settings still scales on top.
6. `web_v13` fails four checks (Esc on the journal menu, camera distance, label size) on v0.21.0 and on the live v0.20.0 alike. The suite is out of date, not the game. Listed as an open item.
7. Version 0.21.0, a minor (G6.11).

- v0.20.0 (Release 7, kit 1.13.0): Records with the 18 stamps and 7 stats, Change controls, Battery saver, backup codes in the slot list, old-save checks, an error log and every sound at one loudness level.
- 2D game, v0.1 to v0.14.8: the pixel and angled game. Fixes only from here.
- 3D v0.1 to v0.11.1 (Godot): six lands with height, glide and climb, 148 finds in 28 sets, museum, cabin, garden, fishing, companions, neighbors, festivals, treasure maps.
- 3D v0.12 The Waylight (2026-11-14): renamed to Keeper of the Hollow. The Waylight story with Princess Elowen, six shards and six guardians. Anna's trail. The speech box and the pill look on all text. One corner Menu button. The KayKit cast and real motions, sitting on benches included. The traveling merchant, bundles that mend the Old Well and the Christmas theme. BC's game standards added.
- 3D v0.13 Closer camera (2026-11-15): Close and low is the new default camera, with Classic, Closer and Diorama in Settings > Camera. Name labels shrink up close. Esc, View, Menu and phone Back toggle the Menu row (G5.1). M opens the Map. Play with only an Xbox controller: A chooses, B goes back, View and Menu open the row (G5.8). Test hooks only with `?test` (G7.8). The wave and animal fixes. Title tag "A cozy quest". Shared kit 1.5.0.
- The split (2026-11-15): the 2D game left this repo. Its pixel view is Pixel Hollow (https://bclark10121-cloud.github.io/pixel-hollow/) and its angled view By Lantern's Glow (https://bclark10121-cloud.github.io/by-lanterns-glow/), each at v0.15.0 in one public repo with its own package and a card on The Game Shelf.

- 3D v0.14.0 Standards catch-up (2026-11-15): the source moved to `game-studio`. The kit Settings menu with full screen in the browser, five save slots with Delete, Tester tools behind a code, How to play, a Menu row in the standard order, pause behind every panel and on focus loss, second-press confirms, its own icon set, three-part version, saves through the kit save store. No new game content.
- 3D v0.15.0 The storybook night (2026-11-16): night only as lore with the keeper's lantern in hand, the night track "Prairie nights", the Storybook journal look (parchment, ribbon names, type-out text, voice blips, the journal menu), A on a controller moves the speech on, the bench fix. Only Home Meadows open while it is polished (`data/lands.json`), four glades, four paths, fifteen lamp posts, three benches and three signposts (`data/meadows.json`), and neighbor portraits in the speech box.
- 3D v0.16.0 Meadow nights (2026-11-16): fireflies, moths at the lamps, rings on the pond, owls and frogs, the Old Well glow (00a in part), new night music "First Light Particles" and indoor music "Peaceful 3" (BC's pick, 9 in part), the find card, pill buttons and choice buttons under speech (2 in part), Elowen and Pond King portraits (6), storybook touch buttons (19) that hide while a key or controller is in use (G5.3, E5.4).
- 3D v0.17.0 Up and over (2026-11-16): a swim stroke (11), three ladders to ladder-only places (the West Field rock, the Old Woods lookout tree, the old watchtower) with a hand-over-hand climb that cliffs use too (12), a new glider of cream cloth wings with a red border (20), five secret spots with notes from Anna (15).
- 3D v0.18.0 Home comforts (2026-11-16): KayKit furniture in the cabin with a bed, a couch corner and picture frames (13). Barrels, crates, sacks, a wheelbarrow, a bucket and pumpkins around Home Meadows (14, in part). A song per area of Home Meadows and a Music choice in Settings (9). BC's fixes the same day: every long talk in the storybook speech box page by page (the Pond King first), the notice board as speech with pill buttons, solid hollow logs and five more camera styles.
- 3D v0.18.1 (2026-11-16): BC's ask. The night cricket bed is gone, and Settings has an Ambience volume for owls, frogs, cave drips and wind.
- 3D v0.18.2 (2026-11-16): BC's ask. The touch buttons leave the screen the moment a controller is used (they stayed drawn before), and Settings > Touch buttons offers Auto, Always or Off.
- 3D v0.19.1 (2026-11-17): BC found the three lantern start screens too alike. Keeper gets its own: the Waylight tower on its island at night, beam, shards and parting clouds (`scripts/title_art.gd`). Pixel Hollow keeps Lantern Hill.
- 3D v0.19.0 Lantern Hill and the talk box (2026-11-17, Release 6): the shared start screen (G5.21, kit 1.10.0) with Lantern Hill and the Waylight tower (item 24, option A). The talk box standard (G5.20): the box grows up from 40 percent down the screen, talk stays until closed (short notes with no speaker still leave), Press A for more or Press A to close, the closing press never reopens the talk, a tap moves it on.

## Now

- Fixed in v0.24.0. Bug found 2026-11-20: photo mode (P or the right stick press) during the opening story closes it through `hud.hush()`, but `talk_after` still holds the welcome line. The welcome then shows after the next talk the keeper finishes. Proposed fix: `hush()` clears `talk_after`, or the opening story runs its `after` when it is cut short.
- Test fix 2026-11-20 (no release): the browser suites from before v0.14 start through the `slot` test hook (`tests/slot_start.py`). `web_v12` and `web_v12_e2e` check the opening story in the speech box. Results in `docs/roadmap.md`.
- Staged for the next release (BC, 2026-11-19, 10:32 PM): full screen by default in the browser (G5.11, standards 19b). Pull kit 1.17.0 with `sync_common.sh`: the game goes full screen on the first tap, click or key press, and remembers when the player turns it off. Test: `tests/common` browser run, first click sets full screen. Also take G6.20 (120 frames a second) at the same release.
- Playtest sweep results (BC, 2026-11-19, 8:59 PM):
  - Good: upright camera, upright Menu book, overall feel since the storybook releases.
  - Decided: move the opening story cards into the storybook speech box.
  - All judgment calls from v0.21.0 and v0.21.1 confirmed.
Releases A, B and C are done (v0.16.0 to v0.18.0). Waiting on BC: whether the opening story cards move to the speech box too, and what comes next from the list below.

Item 24, the Lantern Hill title card, shipped in v0.19.0 (BC said go on 2026-11-17 with Release 6). The rest is BC's pick.

## Asked for by BC, not built yet

00a. In part in 3D v0.16.0 (fireflies, moths at lamps, pond ripples, owls and frogs, the Old Well glow) and v0.31.0 (drifting leaves, swaying grass, the crooked tree, benches at views, lived-in clutter). Still to discuss: the rest of this list. Feedback from an r/aigamedev thread on another dev's cozy 3D world, mapped to this game (BC, 2026-11-15).
   - Life and sound: fireflies, moths at lamps, drifting leaves, swaying grass and trees, ripples in ponds, night sound layers (crickets, owls, wind, water).
   - Light and mood: a dark base, warm pools of lamp light, cool moon rim light, distance fog, one lit landmark per area (the Old Well, the Waylight tower, a giant crooked tree).
   - Layout: gentle hills instead of flat ground, worn dirt paths, lamps at path crossings and benches at views with uneven gaps, lived-in clutter placed on purpose (firewood, a lantern on a fence post, a fallen log, mushroom rings).
   - New look: cel shading with outlines, less plastic shine, a tighter palette, a stylized nature pack (KayKit CC0 on patch.gg) or Meshy trees in place of cone trees.
   - Process: reference pictures for every model, a screenshot after each change, one model at a time against a written art bible, a strict separate reviewer.
   - Adapted or skipped: night variety (clear moon, mist, light rain, firefly nights) in place of sunny weather. Fantasy versions of urban props. Staying on Godot. No meshes from other games. FSR and DLSS help PC only.
   - Caveat: the browser and Android builds use Godot's lighter renderer. True volumetric fog and depth of field do not run there, so mist and light pools get faked. Many real lamp lights cost frame rate on the Retroid.
00b. To discuss (BC, 2026-11-15): a set of reference sheets made with Gemini and Meshy in BC's Chrome. Ideas: the keeper with the lantern (front, side, back), night props (lamps, benches, signposts, fences, carts), trees and nature, landmarks. Meshy charges credits per model.
01. Custom story characters through BC's pipeline (Claude prompts, Gemini images, Meshy models, Claude brings them in), as an alternative to the KayKit cast. One test character first.

0. Standards open items: older suites moved to the new menus as releases touch them, and the engineering open items in `STANDARDS_OVERRIDES.md`. The title card keys and one-line description are done in v0.14.0.
1. The four new biomes with their guardians and the ending of the Waylight story: Lantern Marsh, Hilltop Ruins, Hollow Peak and Tidepool Isles. BC set this as the next content release.
2a. Built in 3D v0.15.0. New look for text, pop-ups and menus (BC, 2026-11-15): "I still dont like the menu and text box that display." BC picked option A, Storybook journal, out of three mockups (10:54 PM, after first picking Lantern glow), and said yes to voice blips with an off switch. Spec and mockups: `docs/ui/storybook-journal-spec.md`.
2. Storybook UI pass. Done in 3D v0.16.0: warm pill buttons, the find card, choice buttons in speech. Still open: a tabbed Settings menu (the Settings panel is a kit piece, so it needs a kit change BC approves).
3. Toy diorama direction: tilt-shift, denser toy-like scenery, a camera nearer top-down, puzzle places per guardian, about 50 small hidden collectibles.
5. Left over from the Waylight build. Done in v0.34.0: neighbor lines that react to shards, a boon per shard and the Waylight chapter names (for the four shards in reach). Guardian models: done for the four guardians in open lands. Still open: lines, boons and models for the guardians of the closed lands.
6. Speech box follow-ups: a look on a real phone next to the touch buttons, portraits for the five guardians in the lands that are off. Done: neighbor portraits (v0.15.0), Elowen and the Pond King portraits and choice buttons (v0.16.0).
6c. Fixed in 3D v0.15.0. Bench sitting fix (BC, 2026-11-15, seen on his phone at the Hollow Mountain summit): when you sit on a bench the character sinks into it and the seat and back pass through the body. Check every bench, on flat ground and on slopes (summit, snow lookout, high lake, hill lookouts), and the campfire rest pose. Likely cause: the sit spot sits 0.6 in front of the bench at ground height, then the body is pulled 0.55 back and only 0.1 up, which does not match the seat height of the KayKit Sit pose. Add a check to `web_v12_motions.py` that the hips rest on the seat.
7. Done in v0.36.0 (the opening flight, 60 s) and v0.39.0 (a 15 second scene for each shard, BC's "Shard flies home"). Old Rime's and the lizard's scenes are built from data and show once their lands open (not tested). Open items in 55.
8. World and scenery restyle toward a storybook fantasy look, with hobbit-style homes.
9. Done in 3D v0.18.0. Music: a song per area of Home Meadows and a Music choice in Settings. Done in 3D v0.16.0: the night music "First Light Particles" and the indoor music "Peaceful 3", both CC0, BC's pick.
10. Settings page redesign. 3D v0.14.0 moved every setting to the shared kit Settings menu. A storybook look for it is still open.
11. Done in 3D v0.17.0. Swimming animation: the KayKit Crawl motion laid flat on the water.
12. Done in 3D v0.17.0. Ladders with a climb motion and three ladder-only places in Home Meadows. More ladders come with the other lands.
13. Done in 3D v0.18.0. House furniture from patch.gg: KayKit Furniture Bits for eight pieces, the bed and a couch corner. The other 16 earned pieces still use simple shapes.
14. In part in 3D v0.18.0: 15 KayKit props around Home Meadows. Still open: models for the finds (they are icons and simple shapes today) and props in the other lands.
15. In part in 3D v0.17.0: five secret spots in Home Meadows with notes from Anna. More come with the other lands.
16. Free demo app on Google Play.
17. Game reviews to borrow from: a wildlife photo adventure, a village life game and short hiking adventures.
18. Rename the game to The Waylight Wander. Filed by BC as backlog. Nothing renamed.
19. Done in 3D v0.16.0. On-screen buttons: parchment discs for Jump and Act and a parchment stick, shown only while playing by touch.
20. Done in 3D v0.17.0. Glider look: moth-like cloth wings in cream with a red border, dark veins, a wooden spar and two ribbons. Original, built in code.
21. In part in 3D v0.15.0 (larger open areas, paths and lamp posts in Home Meadows). Still open: towns, farms, roads in the other lands, a bigger map. A bigger, more lifelike world (BC, 2026-11-15): bigger biomes, more open space between areas and denser scenery in others. Towns in some areas with farms, farm animals and several buildings. Roads with light posts at the crossings, and touches like that. Overlaps item 8 (storybook restyle) and idea 6 (Village Buildings). Roads bring in the road rules G6.5 and G6.6, which the game skips today. Bigger lands need the reach and access reports, the end to end walk and a frame rate check on the Retroid.
22. Suno music, optional (BC, 2026-11-16, waits on G8.7). The Home Meadows songs are BC's picks and stay. Suno is an option for the lands still on code-made music when the four new biomes come (item 1).

35. Something new every night (BC said yes 2026-12-03, three small releases). Done: v0.25.0 Night kinds, v0.26.0 Journal hints and the warm lantern, v0.27.0 The night wanderer (Tansy).
36. Autumn Woods, two small releases (BC 2026-12-04). Done: v0.28.0 The Autumn Woods (switched on, bridge, Grandmother Owl, shard 2). Done: v0.29.0 Dressing the woods. Item 36 is done.
37. Done in v0.29.1 except the lines moved to item 43. Open items from v0.24.0: `web_v04` fixed in v0.28.0. `web_v08` still sets the old Classic camera through `cfg={"camstyle": 0}` and need the three cameras. The echo bonus in `world.nearest()` still lets the well's prompt reach Mira's strip. `hud.say()` during the opening story still leaves the welcome waiting. The tree fade needs a frame rate check on a phone and the Retroid. From the v0.24.0 fresh review: `_rim()` makes new materials and box meshes per edge piece (E2.3), a panel that cuts the opening story short shows the welcome behind it, the West Field rock's square cap overhangs its six-sided pillar by about 0.8 m (a look call for BC), and nothing yet checks that the well portrait and story cards still match the new well.
38. Done in v0.29.1 except the lines moved to item 43. Open items from v0.25.0: a frame rate check of mist, moon glints and firefly nights on a phone and the Retroid. `web_pad` start-up lines miss on a busy PC (the slot loads slower than the test waits). `web_v16` Elowen choice lines fixed in v0.29.0 (the suite stood between the well and the net). The Map "finds left" count includes Night Wonders hidden tonight. Fast test runs draw no rain, so `web_v25` reads `rain_on`.
39. Done in v0.29.1 except the lines moved to item 43. Open items from v0.26.0: a real finger swipe on the Journal and the lantern light on a phone and the Retroid. `web_pad` waited only 8 s for the slot to load, which a busy PC overran. It now waits up to 45 s (fixed in v0.26.0). Browser suites use fixed ports that other sessions also use (8796, 8798).
40. Done in v0.29.1 except the lines moved to item 43. Open items from v0.27.0: Tansy on a real phone and the Retroid. From the fresh review: the staff trails her hand by one frame and its ribbon faces one fixed way (`world.gd` `_wander_staff()`), and nothing checks that the staff stays in her hand. If the night turns during her three page hello, she moves and her buttons open where she no longer stands. If the keeper stands on her next spot when the night turns, her solid appears inside the keeper. Her capsule on the two path spots (the Glade trail bend and the Shore lane) is not walk-tested. Go to Tansy drops the keeper 1.6 m south of her, which may be water at the pond spot. Go to a place > Tansy is not hidden when Home Meadows is off. The stamp called Wanderer (open every land) may read as hers. `loudness.py` needs ffmpeg, which BC's PC lacks (no audio changed in v0.27.0).
41. Done in v0.29.1 except the lines moved to item 43. Open items from v0.28.0: the woods on a real phone and the Retroid (frame rate with the woods built). Gliding at the river wall is checked by height only, not in a browser. The Journal draws cells for finds in closed lands. The "lands" stamp needs Bram (cave) and cannot be earned. Juniper's level 4 tale speaks of the peaks as climbed. Anna's camp still needs all nine well stones. The Pond King's give line has no portrait. Suites not run on this build: `web_v07`, `web_v08`, `web_v12`, `web_std` and the full end-to-end run.
42. Done in v0.29.1 except the lines moved to item 43. Open items from v0.29.0: the woods' lamps, mist and fireflies on a real phone and the Retroid (frame rate). Wooden Inn's loop seam and loudness (override 6). Five older Home Meadows posts closer than 4 m to a thing (worst 1.4 m, (39,45) and (7,37)). `lamps_near()` repeats `wander_report()`'s list. With Home Meadows off there is no night-kind look. The 8.2 MB song loads at start (G6.16 first-screen budget not measured).
43. Open after v0.29.1 (carried from items 37 to 42): frame rate on a real phone and the Retroid for the tree fade, the night kinds (mist, moon glints, fireflies), the woods, the woods' lamps and Tansy. A real finger swipe on the Journal and the lantern light on a phone. `loudness.py` needs ffmpeg, which BC's PC lacks. Wooden Inn's loop seam and loudness (override 6). The full end-to-end run. The G6.16 first-screen budget: `snd.title_ms` logs the time to the title card (about 7 s on BC's PC, under the 10 s line, not yet checked by a suite). `web_v08` checks the Diorama camera only.

44. Open after v0.30.0: frame rate on a real phone and the Retroid with two trees per wooded tile (up to 56% more triangles in the deep woods) and the wider firefly clouds. The kit moves the pre-v0.14 `user://save.json` before the game's save upgrades are set, so that ancient file would load with a 2 m spot (a kit change, needs BC's yes). Everything in item 43 stays open.

45. Open after v0.31.0: frame rate on a real phone and the Retroid with the grass (about 6,100 tufts in Home Meadows and 4,700 in the woods), the falling leaves and the crooked tree's light. Everything in items 43 and 44 stays open.

46. Open after v0.32.0: frame rate on a real phone and the Retroid in the caves (the Hush's and the Old One's lights sit outside the lamp light budget). The "friends" stamp needs every villager, including Frost and Sol in closed lands, so nobody can earn it. The Journal's Anna stories count still includes closed-land tales. A cave save from the 3 m tile builds (v0.30.0 and v0.31.0, caves off) is not moved to 2 m. Cave lamps, music and walk-in spots are v0.33.0. Everything in items 43 to 45 stays open.

47. Open after v0.33.0: frame rate on a real phone and the Retroid with the cave lamps and nooks (about 5 more draw calls for the lamps and up to 12 for the nooks, by mesh count, not measured on a device). Nobody has listened to Crystal Cave in the game: its loop has about 55 ms of silence and it peaks at 0 dBFS (override row 7, agreed by BC 2026-12-06). The author asks to be told when the song is used. From the fresh review, not done: each solid piece makes its own collision shape, the 22 cave lamps add 34 shapes to the world body one by one, the lamp meshes have no draw distance limit (E3.4), `_lamp_lights()` sorts about 50 lamps every 0.4 s, the song loads on first entry to a cave, the glow threads pass through the keeper's head. The page and Shelf pictures still show no cave. Everything in items 43 to 46 stays open, except the guardians' lights, which are in the lamp budget now.

48. Open after v0.34.0: frame rate on a real phone and the Retroid with the glint and the shard lights (emissive only, no new real lights). Nobody has seen the summit halo from the valley in a browser or on a phone, and its fade may only pop in on the phone renderer. Nobody has looked at the hush stones, the owl ring or the lake glow in a picture. The glint's unused instances sit at the world origin, so its culling box is large. The glide reach check models a straight glide and a fast swoop, not every chain of dives. `web_v07` fails on reeling a bottle in from the shore with the rod (and then counts the kept bottles as 1, 1). It fails the same way on the v0.33.0 build, so it is older than v0.34.0. Likely from the bigger tiles in v0.30.0 (the bottle lies further out than the rod's 9 m reel). Not fixed yet. Everything in items 43 to 47 stays open.

49. Done in 3D v0.36.0. Asked for by BC 2026-12-06, v0.36.0, after the pause: a 60 second opening animation in place of the opening story pages you click through, with a way to skip it. BC's picks: a camera flight over the real 3D Hollow at night (the Waylight on the mountain, the storm, shards falling, the Old Well) with the story text as short captions, music only, no voice. Item 7 in part.

50. Done in v0.35.0 (twice the ground). Open after it: frame rate on a real phone and the Retroid with twice the trees and grass (deep woods about 1.6 times the triangles, plants have no draw distance). The end to end walk on the bigger lands. The rod's 9 m bottle reel did not grow with the tiles (see `web_v07` in item 48). Older than v0.35.0 (they fail the same way on v0.34.0): `web_v03` fast travel to The Shore, and its Snowy Peaks trail check while the peaks are off. `web_v04` climbs the mesa in Sunny Canyon, which is off, so it needs an every-land-on build. From the fresh review: each tree makes its own collision shape (twice the shapes now), the mist sheets are twice as wide on screen (fill cost on phones not measured), the log mouth walkway still ends 3 m out, step planks run 0.19 m past their tile, and the Pond King's 8 m glint reaches fewer finds now they stand further apart. After v0.35.0 the work pauses until BC has more tokens.

51. Open after v0.36.0 (fresh review, 2026-12-07): the opening flight. (a) Turning the phone mid flight: the flight camera's `keep_aspect` is set once at its start and only follows the keeper's camera in shot 7. (b) A game killed mid flight (app closed or swiped away): check where `saved_pos` and the keeper load next time. The keeper stands still at the start spot, so it should load there, with `intro` set and no flight. (c) A touch begun before the flight starts (a held stick or Jump) and let go during it: check the stick and Jump are not left held when play comes back. Also the frame rate on a real phone and the Retroid during the storm. (d) Known bug, shipped by BC's choice (2026-12-07, "Ship, note it"): a click on Skip and Esc in the same moment end the flight and also open the Menu row, paused. Esc closes it. The fake player (G7.15) found it. Two fixes (ignore Esc, B, Menu, View and Back for 300 ms, then also for 3 frames after the end) pass `opening_check` headless but `web_v36` still fails its "Skip and Esc together" check twice in headless Chrome at 1 to 2 fps. The real cause is not found yet. Fix it first in the next release. Fixed in v0.37.0 (piece 1, commit 1ed76ce): in the slow browser each event landed in its own frame, so the window is now 500 ms and 8 frames. (e) From the fake player: one click on Skip after a key press skipped in `web_v36` after the fix, but nobody has tried a real phone tap. `skip_at` can be wrong after several resizes in a row (tests only).

52. Done in 3D v0.37.0. Asked for by BC 2026-12-07, v0.37.0: "the world needs to be 2x size again". BC picked "Twice the ground" like v0.35.0: outdoor tiles 4.25 m to 6 m. The caves, the cabin and the museum keep their tiles. The keeper and the houses keep their size. Old saves move to the same tile (save version 4, like `_save_2_to_3`).

53. Phone part done in v0.38.0 Lighter woods: trees have a draw distance, simple far shapes and simple shadows (0.2 to 0.3 million triangles a frame in the woods on the PC, was 0.8 to 1.3 million). BC checked his phone in the woods on 2026-12-16: "Smooth now". Still open: the frame rate on the Retroid (Settings > Frame rate, in the Old Woods and the Autumn Woods), mist, rain and firefly nights and the Christmas theme with the new batches. With Home Meadows off `_lands_off()` hides every plant batch, the woods' too (older than v0.38.0, Home Meadows is always on). The rest as before: open after v0.37.0 (twice the ground, again): frame rate on a real phone and the Retroid with eight trees a wooded tile (deep woods 1.27 to 1.35 times the triangles of v0.36.0, plants have no draw distance) and the 6,286 solid shapes. Grass blocks per land doubled (112, cap 160): the per-frame count matches v0.36.0 on desktop, not yet measured on a phone. The end to end walk on the bigger lands. Browser suites on this build: `web_pad`, `web_v36`, `web_v13`, `web_v15`, `web_v28`, `web_v32`, `web_v17`, `web_v12_village`, `web_v18` and the review check pass. `web_v11_1` ran into its time limit after 68 passing checks and no fail. Older than this release: `web_v02` (the cave check wants the music `cave`, which is `crystal` since v0.33.0, and Snowy Peaks and Sunny Canyon are switched off), `web_v03` and `web_v04` as in item 50. `web_v12` and `web_v12_e2e` need an every-land-on build and were not run. The overworld now ends 64 m north of the cabin room's region (169 m before): one more growth would need `REGION_OFF` moved. The rod's 9 m bottle reel and the Pond King's 8 m glint did not grow with the tiles. `web_v03` fast travel to The Shore still checks 2 m tile metres.

54. Open after v0.38.0 (test upkeep): since kit 1.31.0 the browser build's page loads `/plays.js`, which only the live site has, so every local suite logs one 404. `web_v28` exits 1 on any console error (its 30 checks pass), the others only print it. Let the suites skip a `/plays.js` 404.

55. Open after v0.39.0 (shard scenes): not seen on a phone or the Retroid (shot 1 upright, the frame rate while a scene plays). The pad's Menu and View, the phone's Back, a tap on Skip and focus loss are checked headless only (`shard_scene_check`), not in the browser. Reduce motion and the sound (the landing chime, the wind on the mountain) not checked by eye or ear. Guardians are not solid, so a keeper standing inside one gets shot 1 without the keeper-out-of-the-way rule. At the 0.95 m talk spot the Pond King's head touches the keeper's in shot 1. Grandmother Owl live and the Hush with the keeper beside it are seen partly from behind. Once the `dawn` flag exists (not reachable yet) shots 2 and 3 would show the land's hour under a caption that says night. A reload during the give line or the scene drops the "A shard of the Waylight!" slip (the HUD hint still points to the Old Well). `web_v39` proves the slips come after the scene through either slip (the test state shows only the newest). Shots 2 and 3 search their cameras again on each replay (a few ms). Old Rime's and the lizard's scenes untested (lands off). `web_v12` and `web_v12_e2e` (every land on) not run.

## Ideas to choose from (BC picks by number)

1. More caves and places to walk into: grottoes, cellars, a ruin, shops and homes. Works with or without flat terrain.
2. A toy grabber game at the merchant's cart, with no cost to miss.
3. A warp stone per land if the map grows.
4. Build-your-own trail from pieces the guardians give.
5. Keepsakes with a use, such as a lamp that lights something.
6. v0.15 Village Buildings: a general store and Hazel's bakery to walk into.
7. v0.20 Second look: cliff tops and ledges in the first six lands.

## Unfinished standards items (2026-11-15)

From the Open items in `STANDARDS_OVERRIDES.md`, plus what has not been tried on a real device. Each line comes off when it is done. BC picks when.

- G7.9 upkeep: older suites (`web_v03`, `web_v06`, `web_v13` and others) still drive the ten-slot title card and the old Settings page. Each is updated the first time a release touches its area.
- G8.1: music made in code by `tools/make_audio.py` for the other lands. The rule asks for Patch.gg tracks. Home Meadows plays the CC0 night track "First Light Particles" and indoors play "Peaceful 3" from v0.16.0.
- E1.2: about 195 `Array` and `Dictionary` declarations without element types.
- E1.3: the world, the player and the HUD each run an always-on loop.
- E1.5: about 72 play-time checks use `distance_to()` or `length()` in place of squared distances.
- E2.3: 17 places make or copy a material. Most run while a land is built.
- E3.2: check every repeated prop uses `MultiMeshInstance3D` (4 places do today).
- E3.4: no prop sets `visibility_range_end`. Characters have no `VisibleOnScreenEnabler3D`.
- E4.2: physics interpolation is off.
- E4.5: finds and wildlife free their nodes when taken, not pooled.
- E4.6: keyframe compression is off on the imported `.glb` files. VRAM not measured.
- E5.2: the default Picture setting renders 3D at full scale. No 60 fps cap on mobile.
- E6.3: music and ambient loops are mono `.ogg` at about 72 kbps. The rule asks for 96 to 128 kbps.
- Real device check: nothing tried on a real device since v0.13 (BC tried v0.13 on his phone and the Retroid). v0.15.0 adds lamp lights and the storybook look: check the frame rate on the Retroid.
- Journal side totals (v0.15.0): Anna stories, well stones, keepsakes, errands and festivals still count neighbors and places in the lands that are off.

## Later

1. Google Play: Play Console setup, the 14 day closed test with 12 testers, then v1.0 Store ready.
2. Google Play Games achievements.
3. 3D parity checks, then the 3D build takes over the Play listing.
4. Flat terrain only. BC's call on 2026-11-14: it may not make sense, so it sits last. It would undo Hollow Mountain, the glider and the climbs.

## Not planned (they break the pillars)

1. Swords, shields, enemies and bosses.
2. Hearts, damage, healing items and a hard mode.
3. Timed challenges that hold back a reward.
4. Leaderboards and opponents.
5. Copying characters, names, art, music or maps from any other game.

## Decisions from BC
- 2026-12-16 (v0.39.0): BC picked "Cut scene per shard" (item 7) as the next work. From three choices he picked "Shard flies home": about 15 seconds in three shots, the shard rises from the guardian, the camera follows it to the iron frame on the summit and one pane lights gold, cave shards cut outside for the flight, one caption a shot. The other two were "Guardian's moment" (10 s at the guardian only, the land's own light appears, no summit) and "Long story beat" (30 s, the flight plus a shot of the Old Well glowing with a line from Elowen). He also picked "Replay in More > Story" (the opening, then each shard scene won, outdoors only) over "Play once only".
- 2026-12-16 (after v0.38.0): BC checked v0.38.0 on his phone in the woods and said "Smooth now". No more frame rate cuts (grass, lamp lights or a lower default Picture) are needed for now. Item 53.
- 2026-12-15 (v0.38.0): BC picked "Phone frame rate" (item 53) as the next work, then "Simple far trees" from three choices: trees within about 60 m look as today, past that they turn into simple low-poly shapes out to the fog, so the forest still shows on the horizon. The other two were trees fading out past about 100 m, or the simple trees only on a low Picture setting. Measured on BC's PC with the keeper's Far and wide camera: 0.8 to 1.5 million triangles a frame near the woods (253,000 on the open South Green), 78 to 177 draw calls. Each tree is 320 to 340 triangles, and from the Old Woods about 60 percent of the world's 6,556 trees draw at once: no draw distance, 84 m batches.
- 2026-12-15 (v0.38.0, after the far trees were built): BC picked "Simple shadow shapes": trees keep their full look, but their moon shadow is cast by the simple far shape, since the near trees' shadows (four shadow layers out to 70 m) were most of what was left (474,000 of 726,000 triangles at the Old Woods). The other two were keeping today's shadows (590,000 to 730,000 in the woods) or one shadow layer (blockier, 320,000 to 340,000).
- 2026-12-06: BC said the lands still feel small. He picked "twice the ground" (tiles 3 m to about 4.25 m) as v0.35.0, then a pause. The opening animation moves to v0.36.0. Item 50.
- 2026-12-06 (v0.34.0): BC picked "light plus a helper" for the shard boons, "one line per shard each" for the neighbors, "new names, run on shards" for the chapters and "ship when green".
- 2026-12-06 (after v0.34.0 started): BC asked for a 60 second opening animation with a skip, in the next release. He picked a flight over the game world with captions and music, no voice. Item 49.
- 2026-12-06 (v0.33.0): BC picked "lanterns up, crystals down" for the cave lamps, "dressed nooks" for the walk-in spots (three per cave, a seat and a line each, the cave map unchanged), song 1 "Crystal Cave (song18)" from three CC0 songs, and "ship when green".
- 2026-12-05 (v0.32.0): BC picked "both caves now": the Cave and the Deep Cave open together with the Hush and the Old One, shards 3 and 4. v0.33.0 dresses them.
- 2026-12-04 (v0.30.0): the areas feel cramped. BC picked "spread it out": the same layout with every place further apart, tiles from 2 m to 3 m (about 2.25 times the ground). Models keep their size. Next after it: Wild ground (fill the new space), the Hollow Caves in two releases, shards that matter, village doors.

- 2026-12-05 (v0.30.0): a tree from the two-per-tile woods blocked the rope bridge. BC picked "clear trees by bridges": no tree or bush stands near a rope bridge's path. The bridge stays where it is.
- 2026-12-05 (v0.31.0): BC said "continue to Wild ground": grass, leaves, clutter, benches at views and a lit crooked tree in the woods, from idea 00a. Next: the Hollow Caves in two releases, shards that matter, village doors.
- 2026-12-04 (v0.29.1): fix the open items 37 to 42 as a patch.
- 2026-12-04 (v0.29.1): the "lands" stamp is earned by visiting every land that is open now. Saves that earned it keep it.
- 2026-12-04 (v0.29.1): Anna's camp keeps needing all nine well stones. A line tells the player more stones lie in lands still closed.
- 2026-12-04 (v0.29.1): the Journal draws cells only for finds in open lands.
- 2026-12-04 (v0.29.1): the stamp "Wanderer" is renamed "Explorer" (same id). The West Field rock's cap becomes six-sided to fit its pillar.
- 2026-12-04 (v0.29.0): the Autumn Woods get their own area music. BC picked "Wooden Inn" (Indieteur, CC0, OpenGameArt) from three CC0 tracks and chose to use the MP3 as is, not level-matched and with no loop fades (no ffmpeg installed). Override 6 (G5.28).
- 2026-12-04 (v0.29.0): Tansy gets 4 spots in the Autumn Woods, 12 in all, in a 13-night cycle (one spot twice, never two nights running, every spot meets all four night kinds).
- 2026-12-04 (v0.29.0): a new set "Autumn Night Wonders", one woods find per night kind (moon, mist, rain, fireflies). Finished sets on old saves stay finished.
- 2026-12-04: the Autumn Woods come back in two small releases. v0.28.0 switches them on with the bridge, Grandmother Owl and the second shard. v0.29.0 dresses them (lamp posts, their own music area, Tansy spots, a Night Wonder or two).
- 2026-12-04: the river stays a wall. The mended bridge and the log tunnel after it are the only ways across. No swimming over.
- 2026-12-04: the shovel stays in the West Field and any second full set gives the Lantern, for good, with the woods on.
- 2026-12-04: Grandmother Owl keeps the big owl stand-in model and gets a speech box portrait drawn from it, like the Pond King.
- 2026-11-14: the game is Keeper of the Hollow. The first lamp keeper is Anna. The lantern is the Waylight. Its pieces are shards. The princess is Elowen. The small folk are the Thimblefolk.
- 2026-11-14: the Old Well belongs to the story. Echoes fill it. The four bundles mend it.
- 2026-11-14: all text uses the rounded see-through pill look.
- 2026-11-14: one Menu button at the top right opens the options in a row.
- 2026-11-14: KayKit characters from patch.gg for every person. The Meshy pets stay.
- 2026-11-14: the game takes its mood from a toy diorama style of top-down adventure. Ideas only, nothing copied.
- 2026-11-14: BC's game standards apply to this game. `STANDARDS_OVERRIDES.md` lists the overrides and open items. Agreed: two repos, and no collision on guardians, well stones, the camp and gift trees. BC judged the other proposals unneeded on 2026-11-14.
- 2026-11-14: the 3D APK is named `KeeperOfTheHollow-v<version>.apk`.
- 2026-11-14: `BACKLOG.md` is the working backlog. `docs/roadmap.md` stays as history.
- 2026-11-15: testing in three levels. A quick check on every build, a Release check (new suites plus the suites for the areas a release touches) on every release, and the full gate with the end to end run on every 5th release and before any production release. To be proposed for game-standards after 3D v0.13.
- 2026-11-15 (later): the every 5th release full gate is withdrawn. The full gate runs only before an Android production release or when BC asks (G7.9).
- 2026-11-15: every release updates this game's card on The Game Shelf (version, picture, description, link).
- Staged work ships only when BC says so. Every release brings the home page link, the APK in chat and the updated backlog.

22. Done in 3D v0.24.0. Camera angles. Decided (BC, 2026-11-16, 5:17 PM): keep three cameras, in this order in Settings > Camera: Diorama (the default), Far and wide, Close and low. Drop Classic, Closer, Over the shoulder, Top down, Toy box and Storybook. Earlier the same day BC was "still not sure which one i like" among the nine styles from v0.18.0.
   - Today the default is Close and low (`camstyle` 3 in `Game.cfg`, `game.gd:171` and `game.gd:367`). The three kept are `CAM_NAMES` 2 (Diorama), 5 (Far and wide) and 3 (Close and low).
   - Saved settings hold the old index. Move them over once: Diorama, Far and wide and Close and low keep their camera. Every dropped style goes to Diorama. Keep the old styles in `player.gd` `CAM_STYLES` or remap with care, since the rule says new styles go on the end so saved choices keep their camera.
   - Update the Tester tools Camera choice and the `web_v13` and `web_v18` camera checks to the three styles.
   - From the 2026-11-16 review: trees between the camera and the keeper still hide the keeper in any style. Fading near trees is a separate item.
23. Opening story cards: still full page. Ask BC whether they move to the speech box like every other talk.
24. Title card redesign, set for the next release (BC, 2026-11-16, 7:39 PM: option A, Lantern Hill, not started). First asked 2026-11-16, seen in Chrome on the Retroid: "It's too plain, needs a more professional look." Today it is a flat parchment page with the name, the version line, one line on the game, Continue, Play, Settings and a controls line in plain text. Ideas to discuss with BC:
   - A real backdrop: the night world behind the card (the Old Well, lamp posts and fireflies, slowly turning) or key art, in place of a blank page.
   - A logo in place of plain text: the name with the Waylight lantern, in the storybook fonts.
   - Storybook buttons: Continue as the main button with the slot's progress on it, Play and Settings beside it in the same size family, a clear focus glow for the controller.
   - The controls line as button icons for the device in use (Xbox, keys or touch), not plain words.
   - Small touches: the version tucked into a corner, title music, a soft fade into play. Fireflies stop with Reduce motion.
   - From the 2026-11-16 review: on a phone in portrait Play and Settings are about 36 px tall and the controls line showed keyboard keys to a touch player. Touch targets of 44 px or more.
   - Keeps G5.5 and G5.12 (name, version line, one line on the game, Continue or Start, Play, Settings, Quit off the web).
   - Picked (BC, 2026-11-16, 5:15 PM): option A, "Lantern Hill", out of three mockups (A Lantern Hill, B Storybook cover, C Living world). Mockups: https://claude.ai/artifact/U93uXXthknHSFK8mHXjTur (landscape 1280 x 720 and phone 390 x 844).
   - Option A spec: a deep night sky (radial #2a2f5c to #0b0d1e) with the lantern painting (`icon_src/icon_master.png`) glowing on the right, faded at its edges, and a few fireflies. Left column: a red ribbon tag "A cozy quest" (#8c2f24), the name in Fraunces bold about 76 px in cream (#fbecd0) on two lines with a warm glow, one Lora italic line under it (mockup: "Relight the Waylight, one shard at a time. No fighting, no rush."). Continue as a wide parchment card (#f2e4c2, edge #6b4a2b) with the Xbox A icon, the slot, the land and "22 of 58 found" plus a green progress bar. Play and Settings as gold-edged pills under it. The focused button gets a gold glow. The controls line at the bottom left as button icons for the device in use ("Tap to choose" on touch). The version small at the bottom right.
   - Phone portrait: the lantern art on top, the title, line and buttons centred under it, every button 52 px tall or more.
   - Judgment calls in the mockup for BC to confirm when it is built: the line under the title, and the land name on the Continue card.
25. Fixed before v0.24.0 (`_act()` turns the page while the speech box shows). Bug: talking loops on the X button (BC, 2026-11-16, on the Retroid). Pressing X again and again while a neighbor talks starts the talk over in a loop. Expected: X moves through the lines, the last press closes the speech box and the talk ends. Likely cause: `hud.gd` `_act()` (about line 1634) only turns the page while more pages wait (`say_queue` or `talk_on`). On a one-line talk or the last page, X falls through to `world.nearest()` and `world.act()`, which starts the same talk again. A already works the right way (`_speech_next()`). Fix idea: while the speech box shows, X does what A does (finish the line, then close), and Act ignores the same neighbor for a moment after the box closes. Add a check to `web_v18` or `web_pad`: press X through a whole talk and the box closes with no restart.
26. DONE in v0.21.1 (2026-11-18): Remove the owl hoot (BC, 2026-11-16).
27. Done in 3D v0.24.0. Fade trees near the camera (from the 2026-11-16 review, BC said yes the same day): trees between the camera and the keeper hide the keeper, worst with Close and low. Only the cabin, the museum and signposts fade today (`Mesh3.fade`). Trees use the plain material (`world.gd` about line 1258). Fade or see-through any tree (and large rock) between the camera and the keeper, with the same look as the cabin fade. Watch the phone and Retroid frame rate, since the trees are many and use `MultiMeshInstance3D` in places. Pairs with item 22 (Diorama default).
28. Christmas theme snow cover (BC, 2026-11-16, 5:19 PM): "there needs to be snow on ground and mountains. It's snowing in the air, but all the grass is still green." Today the theme (`world.gd` `_xmas_build()`, about line 2523) adds ornaments, lights, a wreath, gifts and falling snow (`xmas_snow`) but leaves the ground green. With Settings > Christmas theme on: snow on the grass, on Hollow Mountain and the hills, a light dusting on tree tops, rocks, roofs and fences. Paths stay a little darker so they still read. Water stays water. Turning the theme off brings the green back. Likely a ground tint or snow layer in the terrain material and the tree and rock materials, switched with the theme. Check the night look (snow under lamp light) and the frame rate on the Retroid. Update the Christmas checks in `web_v12_village`.
29. Done in 3D v0.24.0. Make the Old Well look like a well (BC, 2026-11-16, 5:20 PM, seen on the Retroid): "The well doesn't look like a well." Today it is a plain grey eight-sided block with a flat closed top (`world.gd` about line 1687: one `CylinderMesh`, radius 0.9, height 0.9, flat colour 8d8794). The roof, posts, rope and bucket (`well_mend`) only show once the four bundles are in, and the Kitchen Bundle cannot be finished while the goat's land is off, so no player sees them today. Ideas:
   - An open top: a ring of fitted stones with a dark shaft inside, so you look down into it. The Old Well glow (`well_glow`) shines up from the hole.
   - Stone texture or separate stones, moss and a few cracked or missing stones, so it reads as old and dry.
   - A broken wooden frame now: one leaning post, a snapped crossbeam, a frayed rope end. The village mend then swaps it for the full frame, roof, rope and bucket (keep the `well_mended` flag).
   - Check patch.gg for a CC0 well model (KayKit packs) before building one in code. Add any model to `CREDITS.md`.
   - Keep the solid shape the same size so the keeper, Mira and the prompt stay where they are. Check the speech portrait and the story cards that draw the well still match.
30. Done in 3D v0.24.0. Hide the action prompt while someone talks (BC, 2026-11-16, 5:21 PM, seen on the Retroid; the 2026-11-16 playtest saw it too). The prompt tag ("Listen at the Old Well", "Talk to Mira") stays on screen above the speech box during a talk. `hud.gd` about line 1849 shows it whenever there is prompt text, unless photo mode or the journal menu is open. It does not check the speech box. Hide the prompt while the speech box or choice buttons show and bring it back when the talk ends. Related: Mira stands next to the Old Well, so the prompt flips between "Talk to Mira" and "Listen at the Old Well" as the keeper moves. Move Mira a few steps away or have the nearest thing hold the prompt for a moment. Pairs with item 25 (the talk loop on X).
31. Done in 3D v0.24.0. Ladder buried in the West Field rock (BC, 2026-11-16, 5:22 PM, seen on the Retroid near the cabin and the West Field sign): the ladder rungs sit inside the rock, so it looks like a ladder in a mountain. Cause: `world.gd` `_ladder_places()` (about line 4431) builds the "rock" kind from four stacked `Mesh3.rock` shapes scaled 4.4 down to 3.35. That rock mesh is about 0.95 wide, so each layer reaches about 4.2 m out from the centre. The flat top is 4 m square and the ladder leans on the south side only 2 to 2.9 m out (`half` 2.0), well inside the rock layers. The stacked layers also read as a stepped blue mountain at night.
   - Fix: make the rock fit the ladder. Scale the layers so their south face lines up with the 4 m top (about 2.1 m out), or move the ladder out to the rock's real face. Give the rock a rougher, less stacked look (fewer, offset boulders, a darker grey so the night light does not turn it bright blue).
   - Check the other two ladder places the same way: the Old Woods lookout tree (its crown is scaled 2.6 wide and may swallow the top deck) and the old watchtower.
   - Add a check to `web_v17`: no rock or crown mesh within 0.3 m of a ladder rung. Keep the climb path, the top secrets and the reach report as they are.
32. Done in 3D v0.24.0. The keeper walks through the tree trunk on the Old Woods lookout (BC, 2026-11-16, 5:24 PM, seen on the Retroid). On the top deck the keeper can stand inside the trunk. Cause: `world.gd` `_ladder_places()` "tree" kind (about line 4457) draws the trunk from the ground to 3 m above the deck, but its solid shape (`ts`, radius 0.9, height `h`) stops at the deck. Above the deck the trunk has no collision.
   - Fix: a second solid for the trunk from the deck up to the crown (radius about 0.9), or one solid from the ground to the crown top. Check the ladder exit point and the secret chest corner stay clear of it.
   - Same screenshot: the crown sits low (deck height plus 0.6 m, scaled 2.6 wide), so its dark underside fills the top of the view on the deck. Raise the crown or thin it over the deck so the lookout has a view. Pairs with item 27 (fade trees near the camera).
   - The trunk and crown read very dark at night. Check the lamp and lantern light on them.
   - Add a check to `web_v17`: on the lookout deck, walking at the trunk stops the keeper outside it.
   - Related to item 31 (the West Field rock ladder). Check the old watchtower for the same gaps.
33. Done in 3D v0.24.0. No edge on the ladder tops, so the keeper falls off (BC, 2026-11-16, 5:25 PM, seen on the Retroid). Cause: `world.gd` `_ladder_places()` (about line 4431) draws the old watchtower's stone merlons and the lookout deck's rails as looks only (`_box(..., false)`, no solid). The West Field rock top has nothing at its edge at all. Nothing stops the keeper at the edge.
   - Fix: a low solid wall or rail on every side of all three tops (the watchtower, the lookout deck and the West Field rock), with one gap at the head of the ladder so the climb down still works. Make the merlons and rails solid where they are drawn, and add a low stone lip or a rope rail on the rock.
   - Keep jumping and gliding off on purpose possible: the wall stops walking, a jump still clears it. Or make the gap the glide spot. BC to confirm which.
   - Add a check to `web_v17`: walking straight at each edge on each top keeps the keeper on top.
   - Pairs with items 31 and 32 (the ladder places). One release can fix all three.
34. Done in 3D v0.24.0. The keeper falls through the mended bridge (BC, 2026-11-16, 5:26 PM, seen on the Retroid). The deck shows once 8 finds are in, but walking onto it drops the keeper into the river under it. Cause: `world.gd` `_bridge_state()` (about line 1445) shows the deck when the `bridge` flag is set, but adds the deck's solid shape only when the Autumn Woods are on (`Game.land_on("autumn")`). While that land is off the deck is a picture with nothing to stand on. The two end pieces are solid, the middle is not.
   - Fix: add the deck's solid whenever the bridge is mended. Keep the river wall and the rope with its "Not tonight" note at the far end while the Autumn Woods are off, so the keeper walks out to the rope and reads the note but cannot cross.
   - Check the keeper can climb back out of the river at that spot, and that the rope note prompt sits on the deck where the keeper stands.
   - Add a check to `web_v15` (lands switched off, the bridge rope): walk onto the mended bridge and the keeper stays on the deck at its height.

## Judgment calls in v0.19.0 (confirmed by BC 2026-11-19)

1. Short notes with no speaker and up to 90 letters ("Home. Your cabin and garden.") keep their timer, as G5.20 allows for notes. Every talk and every long line waits for a press.
2. A new player sees Play first. Play opens the slot list, so a new game takes two presses instead of one Start press.
3. The Act key (X) and A both move the talk on. The prompt names A, the button BC used on the Retroid.
4. The test for the Continue line now reads "2 of " without the total. The total counts only open lands (58 with Home Meadows alone), not 148.

## Judgment calls in v0.20.0 (confirmed by BC 2026-11-19)

1. Records shows the game's own 18 stamps as its achievements, so the Journal and Records always agree. Some take longer than two hours (Ten Sets, Curator) and Wanderer needs lands that are switched off today (v0.29.1: renamed Explorer, it now counts open lands only). The 2 hour line in G4.10 is for new achievements, and these stamps were already in the game. Ask BC if he wants a shorter list.
2. The game keeps its own "Stamp earned" message, so the kit's achievement note is off.
3. Kit 1.13.0, the newest (G10.4). Back moves to the top of the kit panels now. The game's own panels follow in Release 8.
4. Keeper keeps its own speech box (G5.20). The handoff allowed the kit box only if the tests stayed green, and the story suite was not part of this release. Open item.
5. Loudness: the area songs went about 4 dB down in the files and the game plays them 4 dB louder, so they sound the same. The indoor song was already on target, so indoors is now about 4 dB louder than before, level with outdoors.
6. No Hold or Toggle (G5.23): jump is held to glide only for a moment.
7. `web_pad` and `web_v13` now expect Records in the Menu row. `web_pad` opens Records with the controller.

## Open items from v0.20.0

1. G5.20: move to the kit talk box with the next story release.
2. Release 8: Back at the top of the journal menu, map, More and How to play, and both orientations (G5.30, G6.18).
3. Start screen motion and the title track (G5.21) if not already in place.

