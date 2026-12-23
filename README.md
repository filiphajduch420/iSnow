# iSnow ❄️

**It snows on your Mac.** iSnow is a tiny menu bar app that lets snow fall over everything on your
screen. Snow settles on your windows, the Dock, desktop icons and widgets, icicles grow under
windows you leave alone, snowmen build themselves on the Dock, little skiers ride across it, and a
snowplow comes by to clear the bottom of the screen.

It isn't a wallpaper or a screensaver – it snows on top of whatever you're doing, and every click
goes straight through the snow.

![iSnow – snow drifts on windows, icicles and snowmen on the Dock](media/hero.png)

**Current version: 1.3.2** · macOS 14 Sonoma or later · Apple silicon and Intel · about 4 MB · [MIT License](LICENSE)

## Install

### Download (recommended)

1. Download **`iSnow-v1.3.2.dmg`** (and `iSnow-v1.3.2.dmg.sha256`) from the
   [Releases](https://github.com/filiphajduch420/iSnow/releases/latest) page.
2. Verify the download – with both files in the same folder, run:
   ```sh
   shasum -a 256 -c iSnow-v1.3.2.dmg.sha256
   ```
   It should print `iSnow-v1.3.2.dmg: OK`. The SHA-256 of `iSnow-v1.3.2.dmg` is:
   <!-- sha256 -->
   ```
   ad2a54063a9b0703225ed087f832e996bcc7e27ef9aef8c7f6d31e1c0b41b7c5
   ```
   <!-- /sha256 -->
3. Open the DMG and drag **iSnow** onto **Applications**.
4. Open iSnow. Because it isn't signed with an Apple Developer ID certificate, macOS says it can't
   verify the app. Go to **System Settings → Privacy & Security**, scroll down, click
   **Open Anyway** next to the iSnow message and confirm with **Open**. (Or run
   `xattr -dr com.apple.quarantine /Applications/iSnow.app` in Terminal.) The app is fully open
   source – you can read every line and build it yourself.
5. A snowflake appears in the menu bar and it starts snowing. For snow on the Dock and desktop
   icons, [allow Accessibility](#allowing-accessibility).

**Updating:** quit iSnow and drag the new version onto **Applications**, replacing the old one.
macOS treats every new download as a different app, so the Accessibility switch can still look on
but no longer work (the menu then says *Dock position is estimated*). Once per update, open
**System Settings → Privacy & Security → Accessibility**, select **iSnow**, remove it with **−** and
add it again with **+**.

### Build from source

All you need is Xcode or just the Xcode Command Line Tools (`xcode-select --install`, Swift 6) –
there are no other dependencies.

```sh
git clone https://github.com/filiphajduch420/iSnow.git
cd iSnow
./build.sh --install          # builds and signs iSnow.app, copies it to ~/Applications and launches it
```

| Command | What it does |
|---|---|
| `./build.sh` | Builds `build/iSnow.app` (universal). Signs it with your *Apple Development* certificate if you have one, so Accessibility survives rebuilds; otherwise ad hoc. |
| `./build.sh --install` | The same, then installs it to `~/Applications` and launches it. |
| `./scripts/release.sh 1.1` | Builds the release DMG and its SHA-256 checksum into `dist/` and updates the version and checksum in this README. |
| `./scripts/screenshots.sh` | Renders the screenshots and the snowplow animation below into `media/` – no screen recording needed. |

With full Xcode both architectures are built in one go. With only the Command Line Tools the scripts
build Apple silicon and Intel separately and join them with `lipo` (set `ISNOW_SEPARATE_ARCHS=1` to
force that path).

## Screenshots

| | |
|---|---|
| ![Christmas mode with a tree, lights, Santa hats and Santa's sleigh](media/christmas.png) | ![Big, bright Christmas lights under the menu bar](media/lights.png) |
| **Christmas mode** – a tree, lights under the menu bar, Santa hats and Santa's sleigh | **Christmas lights** – pick the style, the bulb size and how brightly they glow |
| ![The Christmas tree with presents next to the Dock](media/tree.png) | ![Skiers riding across the Dock, one of them in the air](media/skiers.png) |
| **The tree** – twinkling lights, a glowing star and presents next to the Dock | **Skiers** – they ride along the bottom, across the Dock and jump off the end |
| ![The snowplow clearing the bottom of the screen](media/snowplow.png) | ![The ⌥ Option shovel digging through a drift](media/shovel.png) |
| **Snowplow** – pushes the snow into a ridge and throws the rest aside | **Shovel** – hold ⌥ Option and push the snow out of the way |
| ![A moved window drops its drift](media/slide.png) | ![Hard frost with long icicles and frosted windows](media/frost.png) |
| **Move a window** – the drift breaks off and crumbles into clumps | **Hard frost (−20 °C)** – long icicles and frosted windows |

### New in 1.3

| | |
|---|---|
| ![Christmas Eve: the tree, a gingerbread house, candy canes and Santa's sleigh](media/christmas-eve.png) | ![A reindeer rearing up for a snowman's carrot nose](media/reindeer.png) |
| **Christmas Eve** – a gingerbread house, candy canes, a wreath on the window and Santa's new sleigh | **Reindeer** – it nibbles the snow, hops over the Dock and can't resist a carrot |
| ![A penguin and its chick on the snow](media/penguin.png) | ![A snowman rolled by hand next to the Dock](media/build.png) |
| **Penguin** – waddles in, belly-slides down the drifts, sometimes with its chick | **Roll your own snowman** – ⌥⇧ and sweep along the snow |
| ![Snowmen throwing snowballs at each other](media/fight.png) | ![Fireworks at midnight on New Year's Eve](media/newyear.png) |
| **Snowball fight** – ⌥-click a snowman and it answers | **New Year's Eve** – a countdown and fireworks at midnight |
| ![The tree in Advent with candles lit for each day](media/advent-tree.png) | ![The welcome window with Things to Try](media/welcome.png) |
| **Advent** – a new candle on the tree every day | **Welcome** – Accessibility help and a checklist of things to try |

## Features

- **Snowfall** with parallax depth, gusty wind and four presets: Flurry, Normal, Blizzard and
  Snowstorm. Over the window you're working in, the flakes calm down to a light dusting (optional).
- **Drifts** pile up on the visible top edges of windows, on the Dock, desktop icons and widgets,
  and along the bottom of the screen. Hidden parts of a window stay free of snow, and snow never
  grows into a window in front of it. By default drifts keep growing into hills; you can set a
  maximum height instead.
- **Move a window** and its drift breaks off as a slab that crumbles into clumps with a puff of
  powder, carried a little in the direction you dragged it. The clumps land on whatever is below and
  pile up again. A small nudge only shakes off the loose top layer. Close a window and all of its
  snow falls. Switching Spaces keeps the snow on your windows.
- **Auto-hiding Dock** (with Accessibility): as the Dock slides up it pushes the snow lying at the
  bottom up with it – what doesn't fit is thrown off to the sides – and when it slides away again its
  snow falls down to the bottom. Snowmen, the tree and the decorations stand beside the spot where it
  comes up. A penguin, reindeer or skier in its way gets tossed up onto the Dock (and hops off when it
  slides away). Put a snowman on the Dock and it rides up and down with it – it tumbles off when the
  Dock slides away and is picked up again when it comes back.
- **Shovel:** hold **⌥ Option** for a moment and a shovel appears at the cursor. It pushes the snow
  it touches out of the way – on windows, on the Dock and at the bottom of the screen. A quick swipe
  of the cursor without ⌥ only brushes a little snow off the top – the shovel bites much deeper. (macOS doesn't let a background app replace the system cursor,
  so the shovel is drawn next to it.) The menu also has *Shovel Snow at the Bottom*.
- **Snowplow:** when the snow at the bottom of the screen or on the Dock gets deep – 60 pt by
  default, adjustable from 10 to 150 pt – a little snowplow truck, flashing beacon and all, drives across the whole
  screen and over the Dock. Its blade pushes the snow into a ridge ahead and throws the rest aside
  as spray, leaving a clear road behind. *Send the Snowplow Now* calls it right away.

  ![The snowplow driving along the bottom of the screen and up onto the Dock](media/snowplow.gif)

- **Skiers:** every couple of minutes (adjustable from 30 seconds to an hour) a group of little skiers (three by default, up to five) comes
  in at one edge of the screen, skates along the snow at the bottom, jumps up onto the Dock, rides
  across it and jumps off the other end – sometimes with a flip, a spin or a grab – and skis off
  the screen, leaving a faint track. *Send Skiers Now* sends a group right away.
- **Icicles** grow under windows that stay still for a while (and under the menu bar). Move the
  window and they snap off.
- **Snowmen** on the Dock (one to six): each one rolls three balls, stacks them, puts on a scarf
  and a carrot nose, waves and throws snowballs at your windows and icons. Their eyes follow your
  cursor. After a few minutes a snowman falls apart and melts, and later a new one appears. Click a
  snowman to knock it apart – every third hit knocks off a level, and sometimes it fights back.
- **Roll your own snowman:** hold **⌥ Option + ⇧ Shift** and sweep the cursor along the snow at
  the bottom of the screen or on the Dock. A ball grows as it rolls and leaves a trough behind it;
  let go and it stays. Roll a smaller ball into a bigger one and it's lifted on top – three balls
  come alive as a snowman of your own.
- **Fight back:** ⌥-click a snowman to throw a snowball at it. It wobbles, ducks, loses its hat –
  and usually answers with one of its own. With two or more snowmen they sometimes fight each other.
- **Outfits:** every snowman dresses differently – top hats, beanies, buckets and colourful
  scarves (can be turned off for the classic look).
- **Drag a snowman** anywhere – onto a window, next to the Dock, wherever you like. It drops onto
  whatever is below, and if that window moves, it falls again.
- **Penguin visitor:** every few minutes a penguin waddles along the bottom, belly-slides down the
  snow hills and off the Dock, hops over it, waves to the snowmen and hurries away from your cursor –
  sometimes with its chick.
- **Reindeer visitor** (in Christmas mode): now and then a reindeer trots along the bottom, nibbles
  the snow, paws at the drifts and jumps over the Dock. It can't resist a carrot – it rears up and
  bites the nose off a snowman, who finds a new one later. Some visits it's Rudolph with a glowing red
  nose, more often at night and on Christmas Eve. Only one visitor comes at a time.
- **Living weather** (on by default): flurries, heavy snow, gusty blizzards, clear spells, cold
  snaps and the odd short thaw come and go over minutes. Gusts push the snow sideways and blow
  powder off the drift crests. Your sliders set the average and never move; the menu shows the
  weather right now, e.g. *Now: Heavy snow · −7 °C · wind from the west*.
- **Temperature** from −25 °C to +10 °C (or °F). Below zero nothing melts: icicles grow faster,
  longer (up to about 3× in hard frost) and thicker, and windows frost over from the corners – the
  colder, the more. Above zero the snow gets wet and melts quickly, icicles melt and snowmen shrink;
  above +4 °C it turns to sleet and nothing settles.
- **Stays out of your way:** snow at the bottom never covers the Dock's icons and hides behind
  windows, snowmen, the tree and the decorations stand behind windows, icicles never hang into the Dock,
  and snowmen and the tree hide under menus and popovers. Without Accessibility permission the Dock's
  position is estimated.
- **Full-screen apps** (also on Macs with a notch and in Split View) get only a faded snowfall –
  30 % by default, adjustable down to none – and the icicles at the top. Drifts, snowmen and the
  tree hide and come back exactly as they were when you leave full screen or switch Spaces.

  ![Faded snow and icicles over a full-screen video](media/fullscreen.png)

- **Christmas mode** – automatic from 1 December to 6 January (or on/off): a layered fir tree next
  to the Dock with snow on its branches that grows as the snow piles up, ornaments matching your
  lights, a glowing star and wrapped presents. Glass C9 bulbs on a twisted, sagging wire hang under
  the menu bar and along the top of the window you're working in – colorful, warm white, chasing,
  pastel on a white wire, or icicle lights with light running down the strands – with adjustable bulb
  size and glow. A gingerbread house with lit windows and a smoking chimney, candy canes and little
  snowy firs stick out of the snow, a wreath hangs on the front window, snowmen hold presents and
  candy canes, and a few golden star flakes twinkle in the snowfall. Snowmen wear Santa hats, and
  Santa's sleigh – two pairs of reindeer with Rudolph in front – flies across the screen now and then
  (or right away with *Send Santa Now*). In Advent a new candle lights up on
  the tree every day, the star shines on Christmas Eve, and on 24–26 December Santa drops presents
  by the tree. A wooden sign in the snow counts the days to Christmas Eve.
- **New Year's Eve:** the sign counts the hours to midnight, rockets go up in the evening and at
  midnight there's a two-minute fireworks show with confetti and flashing lights. The snowmen wear
  party hats and hold sparklers. *Launch Fireworks Now* puts on the show any day.
- **Extras:** the cursor scatters flakes, sparkling flakes, a custom snow color, frosted screen
  edges, and an option to keep the snow out of screenshots and screen sharing.

### Welcome and Things to Try

On first launch a welcome window helps with the Accessibility permission and lists things to try –
the shovel, dragging and clicking snowmen, moving a snowy window, the temperature, Christmas mode.
They tick themselves off as you do them. After an update, iSnow shows what's new once; a normal
launch never steals focus. *Things to Try…* in the menu brings the list back.

### Updates

iSnow checks GitHub once a day for a new version and shows *iSnow X Is Available…* at the top of
the menu (you can also check in Settings › About). **Install and Relaunch** downloads the new DMG,
checks its Ed25519 signature, copies the app out without running anything from the image, checks its
bundle id, version and code signature, then replaces itself and relaunches. If anything fails,
nothing is installed and you get the download page instead. After an update macOS may ask you to
allow Accessibility again – iSnow tells you when.

### Hide Effects and battery saver

- **Hide Effects** in the menu makes everything disappear for 15 minutes, 1 hour, until tomorrow or
  until you turn it back on – without quitting. The drifts come back exactly as they were.
- **Battery saver** (on by default): on battery, iSnow runs at 30 fps and standard resolution, with
  fewer flakes and no sparkle. You can turn it off on the *Other* tab.

## Settings

Open **Settings…** (⌘,) from the snowflake in the menu bar. If the snowflake is hidden behind the
notch, open iSnow again from Finder or Spotlight and the Settings window comes up.

| Tab | What you can change |
|---|---|
| Snowfall | Preset, density, maximum number of flakes, temperature, flake size, fall speed, wind, sparkle, calm snow over the active window, snow color, living weather and how strongly it changes |
| Drifts | Where snow settles (windows, Dock, desktop icons, widgets, menu bar), unlimited hills or a maximum drift height on windows and at the bottom, pile-up speed, *Shake Off All Snow*, window frost, icicles and their length |
| Snowman | On/off, number of snowmen, size, break between snowmen, standing behind windows or in front of them, *Back to the Dock*, *Build Now*, snowball fight and how often they throw, outfits, skiers – how often and how many at once, *Send Skiers Now*, the penguin and how often it visits, *Send a Penguin Now* |
| Holidays | Christmas mode (off, on, automatic), the tree and its size, lights under the menu bar, Santa hats, light style, size and brightness, lights while the snow is paused, Santa's sleigh, *Send Santa Now*, lights on the front window, the countdown sign, New Year's Eve and *Launch Fireworks Now* |
| Other | Cursor interaction, the snowplow and the snow height it comes at, *Send the Snowplow Now*, frosted screen edges, snow over full-screen apps (opacity), 30 / 60 / 120 fps, sharp Retina rendering, battery saver, launch at login, Fahrenheit, hiding from screenshots and screen sharing, *Restore Defaults* |
| About | Version, *Check for Updates*, automatic update checks, links to the iSnow website, source code and releases, and to the author |

| | | |
|---|---|---|
| ![Settings – Snowfall](media/settings-snowfall.png) | ![Settings – Drifts](media/settings-drifts.png) | ![Settings – Snowman](media/settings-snowman.png) |
| **Snowfall** | **Drifts** | **Snowman** |
| ![Settings – Holidays](media/settings-christmas.png) | ![Settings – Other](media/settings-other.png) | ![Settings – About](media/settings-about.png) |
| **Holidays** | **Other** | **About** |

The app is in English and Czech and follows your system language.

## Permissions and privacy

- **No permission is needed for snow on windows and desktop widgets.** Their positions come from
  `CGWindowList`. iSnow uses only window positions and sizes – no window titles, no content. No
  Screen Recording permission is used.
- **The exact position of the Dock and snow on desktop icons** need *Accessibility* permission (to
  read the positions of the Dock and the desktop icons). Without it, everything else still works
  and the Dock's width is estimated from the apps pinned to it (read from the Dock's preferences) –
  usually close, but it can be off by an icon or two.
- The snow shows up in screenshots and screen sharing unless you turn on *Hide the snow from
  screenshots and screen sharing* (Settings → Other).
- **Network:** once a day iSnow sends one anonymous request to `api.github.com` to look for a new
  version (user agent "iSnow", no data about you or your Mac). Turn it off in Settings › About ›
  *Check for updates automatically*. Downloads happen only when you click *Install and Relaunch*.
  Nothing else goes over the network, there are no analytics, and settings stay in `UserDefaults`.

### Allowing Accessibility

1. Click the snowflake in the menu bar and choose **Allow Snow on the Dock and Icons…**
   (or open **Settings… → Drifts → Allow…**). macOS shows a prompt – click **Open System Settings**.
2. If the prompt doesn't appear, open **System Settings → Privacy & Security → Accessibility** yourself.
3. Turn on the switch next to **iSnow**. If iSnow isn't listed, click **+** at the bottom of the list,
   choose **iSnow** in your **Applications** folder (`~/Applications` if you used `./build.sh --install`)
   and click **Open**.
4. Confirm with Touch ID or your password. Within a second the snowmen line up along the whole Dock
   and snow starts settling on your desktop icons – no restart needed.

**After an update or a rebuild** the switch can stay on but stop working, because an app without a
Developer ID signature looks like a new app to macOS. Select **iSnow** in the list, remove it with
**−** and add it again (step 3). `build.sh` avoids this for your own builds by signing with your
*Apple Development* certificate if you have one (any free Apple ID signed in to Xcode gives you one).

The menu shows *Dock position is estimated* while iSnow doesn't have the permission.

## Performance

iSnow is built to stay out of the way:

- one instanced Metal draw call for all particles and one for all triangles (drifts, icicles,
  snowmen); shaders are compiled from source, so there are no textures or other assets;
- rendered at standard (1×) resolution by default – a quarter of the pixels of a 2× Retina frame
  for the GPU and the window compositor; *Sharp Retina rendering* is optional;
- `CADisplayLink` capped at 60 fps (configurable), 30 fps in Low Power Mode and on battery; an
  optional power-saving mode draws calm snowfall at 30 fps, switching to the full rate only while
  something fast is on screen;
- rendering stops completely when nothing is moving, while the snow is paused or hidden, over
  full-screen apps when their snow is set to none, and while the screen is asleep or locked – no
  timer runs then either;
- window positions are polled 2.5–5× per second (10× while a mouse button is down, 30× while a
  window is being dragged), and Accessibility queries run off the main thread every 1–3 seconds
  (not at all while a full-screen app covers the screen).

<!-- perf -->
Measured on a 14" MacBook Pro (M1 Pro) on AC power with maxed-out settings (6,000 large flakes,
Christmas mode, 60 fps): about 10 % of one CPU core and about 40 MB of memory (version 1.1 used
88 MB). With the optional power-saving mode (Settings › Other), which draws calm snowfall at 30 fps
and switches to the full rate only while something fast moves, it drops to about 4–5 %. The
simulation itself takes well under a tenth of a millisecond per frame; most of the cost is the
system compositing a full-screen layer. The app bundle is about 4 MB.
<!-- /perf -->

### Known limitations

- **Mission Control and Stage Manager:** while Mission Control is open (or windows move into the
  Stage Manager strip), drifts and icicles can float where the windows were before. They line up
  again when you close it.

## How it works

| File | Role |
|---|---|
| `App.swift` | SwiftUI `MenuBarExtra`, the settings scene and the app delegate that wires up screens, polling and power events |
| `SettingsView.swift` | The settings window |
| `Settings.swift` | `@Observable` settings, presets, JSON persistence, launch at login (`SMAppService`) |
| `AppState.swift` | Runtime state shown in the menu: hidden effects, battery saver, full-screen pause |
| `Tracker.swift` | Window positions (`CGWindowList`), the Dock and desktop icons (Accessibility) |
| `Simulation.swift` | Per-screen simulation: flakes, drift height maps, falling chunks, icicles, snowballs, the cursor and the shovel, Santa, and when the skiers and the snowplow come |
| `Snowman.swift` | The snowman's state machine and drawing |
| `Skier.swift` | The skiers: riding along the bottom and across the Dock, jumps, tricks, tracks and drawing |
| `Snowplow.swift` | The snowplow: driving across the bottom and over the Dock, the blade's ridge and spray, and drawing |
| `Christmas.swift` | The tree, presents, the string of lights and Santa's sleigh |
| `Mesh.swift` | Triangle helpers |
| `Renderer.swift` | Metal renderer with a triple-buffered ring of vertex buffers |
| `Overlay.swift` | Click-through overlay window per screen, display link, the snowman's click panel |
| `Snapshot.swift` | Debug mode that renders a fake scene to a PNG |
| `Promo.swift` | Renders the README screenshots and the snowplow GIF – a drawn desktop with the real simulation on top – and every settings tab |

Each drift is a height map with 4-point bins along the top edge of a surface. Flakes that cross the
surface deposit snow into a bin, and a simple slope rule spreads it to the neighbors, so drifts
round off at the ends. When a window moves or disappears, its height map turns into falling chunks
that can land on surfaces further down.

### Debug snapshot

```sh
swift build -c release
.build/release/iSnow --snapshot /tmp/isnow.png
```

This simulates a scene with fake windows, a Dock and icons and saves it as an image – handy for
checking the rendering without screen recording permission. Environment variables change the scene:

| Variable | Effect |
|---|---|
| `ISNOW_TEMP=3` | Temperature in °C (default −15) |
| `ISNOW_SNOWMEN=2` | Number of snowmen |
| `ISNOW_SECONDS=600` | Simulates ten minutes of snowfall first (default 75 s) |
| `ISNOW_MAX=1` | A single zoomed window instead of two |
| `ISNOW_DRAG=14` | Drags a window for 14 frames and captures the snow falling off |
| `ISNOW_WIDGETS=1` | Adds a desktop widget (`=0`: one that snow falls through) |
| `ISNOW_XMAS=0` | Christmas mode with light style 0, 1 or 2 (colorful, warm white, chasing) |
| `ISNOW_LIGHTSIZE=2` | Size of the Christmas light bulbs |
| `ISNOW_GLOW=1.5` | How brightly the Christmas lights glow |
| `ISNOW_SANTA=1` | Sends Santa's sleigh just before the picture is taken |
| `ISNOW_SKIER=1.5` | Sends a group of skiers 1.5 s before the picture |
| `ISNOW_PENGUIN=20` | Sends a penguin along the bottom 20 s before the picture |
| `ISNOW_BUILD=1` | A snowman rolled by hand and a half-rolled ball |
| `ISNOW_FIGHT=1` / `ISNOW_PARTY=1` | A snowball fight moment / party hats and sparklers |
| `ISNOW_WEATHER=blizzard` | Forces a weather phase (`flurry`, `steady`, `heavy`, `blizzard`, `clear`, `coldsnap`, `thaw`; `live` runs it, `log` prints two hours) |
| `ISNOW_WEATHER_SPEED=40` / `ISNOW_GUST=1` | Fast-forwards the weather clock / adds a full gust before the picture |
| `ISNOW_DATE=2026-12-31T23:58:00` | Pretends it is that local time (holidays, countdown, New Year's Eve) |
| `ISNOW_FIREWORKS=1` | Starts a fireworks show 7 s before the picture |
| `ISNOW_NOTCHFULL=1` | After a minute, a full-screen app below the notch with the menu bar hidden |

## Changelog

### 1.3.2 – 23 December 2026

- **The tree, the decorations and snowmen stand behind your windows** – a window hides exactly the part it
  covers instead of letting it shine through. For snowmen, *Snowmen stand behind windows* in Settings turns
  it off
- With an auto-hiding Dock, a maximized window no longer counts as a full-screen app and hides the snow
- Snowmen no longer fall over and over at the edge of the screen, hang in the air after switching Spaces or
  pile up in one place with the Dock on the right
- Santa and the snowplow leave no sparks and snow over full-screen apps
- A window gets its latest drift back after full screen, even when you moved it in between
- The menu shows the temperature the snow really follows
- Updates show the download progress and check that your macOS is new enough; *Restore Defaults* turns the
  daily check back on
- Less work while paused and when nothing on the screen changes

### 1.3.1 – 23 November 2026

- **Apple Pay works with iSnow running** – the snow steps aside while a payment sheet is open, so the
  Touch ID / *Confirm with iPhone* part shows up again, and comes back when it closes
- Snow on a desktop icon falls off when you delete or move the icon instead of hanging in the air
- Over a full-screen app the menu bar snow and icicles hang from the top of its window

### 1.3 – 12 November 2026

- **Updates inside the app** – a daily check and one-click *Install and Relaunch*, verified with an
  Ed25519 signature
- **Welcome window** with a *Things to Try* checklist that ticks itself off
- **Roll your own snowman** (⌥⇧ + sweep), **throw snowballs back** (⌥-click), and **outfits** for
  every snowman
- **Penguin visitor** with its chick now and then
- **Living weather** – intensity, wind and temperature change on their own
- **Christmas mode turns itself on** (1 Dec – 6 Jan), Advent candles, lights on the front window,
  Santa's presents and a countdown sign
- **New Christmas tree** – layered fir with snow on the branches that grows with the drifts and
  ornaments that match the lights
- **New Christmas lights** – glass C9 bulbs on a twisted wire, plus *Pastel* and *Icicle lights*
- **Christmas decorations** – gingerbread house, candy canes, snowy firs, a window wreath, presents in
  the snowmen's hands and golden star flakes
- **Reindeer visitor** (sometimes Rudolph) and a **redrawn Santa's sleigh** with a reindeer team
- **Auto-hiding Dock** – snow rides up with the Dock as it slides in and falls off when it slides away
- Back from a full-screen app the snowfall carries on where it was instead of starting again at the top
- **New Year's Eve** – countdown, evening rockets, a fireworks show at midnight, party hats and
  sparklers

### 1.2 – 12 November 2026

- **About** tab in Settings with the version and links to the iSnow website, the source code,
  releases and the author
- **Smoother snow over full-screen apps** – it now falls at your frame rate (60 or 120 fps) instead
  of a fixed 30 fps
- **Heavier snow by default** – 25 % denser with 25 % bigger flakes (the presets scaled to match)
- **Lighter on resources** – about half the work per frame, no more main-thread hitches from scanning
  running apps, slower polling while nothing changes, GPU memory freed while hidden; memory use
  dropped from about 88 MB to 40 MB
- Optional: draw calm snowfall at 30 fps to save power (Settings › Other, off by default)
- Fixed a snowman's cut-short wave keeping the full frame rate

### 1.1 – 11 November 2026

Snowplow, skiers, Hide Effects, battery saver, faded snow over full-screen apps, snow texture,
Santa's sleigh, snowmen's eyes following the cursor, the ⌥ Option shovel, calm snow over the active
window, Fahrenheit, and many fixes from a full review – see the
[release notes](https://github.com/filiphajduch420/iSnow/releases/tag/v1.1).

### 1.0 – 11 November 2026

First release: snowfall with wind and presets, drifts on windows, the Dock, desktop icons and
widgets, icicles, temperature, snowmen on the Dock and Christmas mode.

## Contributing

Issues and pull requests are welcome. Please keep the app lightweight: no third-party
dependencies, no extra assets, and nothing that runs when nothing is moving.

## License

[MIT](LICENSE) © 2026 Filip Hajduch
