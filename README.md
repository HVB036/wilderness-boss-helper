# Wilderness Boss Helper

A RuneLite plugin for Old School RuneScape that covers everything you need while killing Wilderness
bosses: which prayer to have on, what the boss is about to do, who just walked into your area, and
whether you can still get out.

The plugin is **read-only**. It observes the game and draws information on your screen. It never
sends input, never clicks anything and never reacts to the game on your behalf, which keeps it
inside Jagex's third-party client rules and the Plugin Hub review guidelines.

---

## Features

### Prayer switch helper

A banner at the top of the screen showing the protection prayer the boss in front of you needs.
Green when it is already on, red and pulsing when it is not.

- Venenatis and Spindel switch between melee (adjacent) and magic (at range); the banner follows
  your actual distance to the boss instead of showing one fixed prayer.
- Optionally hide the banner while you already have the right prayer up.

### Boss mechanics

- **Minion warnings** — Skeleton Hellhounds (Vet'ion / Calvar'ion), spiderlings (Venenatis /
  Spindel), Scorpia's guardians and offspring. A live minion counter sits on the status overlay so
  you know a healer is still up.
- **Phase warnings** — a warning when Vet'ion or Calvar'ion enter their Reborn phase.
- **Special attack warnings** — the Chaos Fanatic's "Burn!" and the Crazy archaeologist's
  "Rain of Knowledge!" are read straight off their overhead text, so you get the warning on the same
  tick they shout it.
- **Boss health** as a percentage.
- **Respawn timer** — the plugin measures the real respawn gap from your own kills and counts down
  with it from then on. Before it has a measurement it counts up instead, so it is never wrong, just
  occasionally less precise.
- **Mechanic reminders** — a short per-boss cheat sheet, off by default, on the status overlay.

### PKer warning

- A list of every other player inside your alert radius, closest first, with combat level, distance,
  skull status, wielded weapon and an estimated GE value of their visible gear.
- Anyone actively attacking you is flagged separately.
- Tile markers and distance labels drawn over the players themselves.
- Sound, chat and desktop notification when someone enters the radius. Friends can be ignored (but
  a friend who is attacking you is still shown).
- Alerts are armed only inside the Wilderness, and re-arm when you leave, so crossing the ditch
  tells you who is already standing there.

### Escape info

- Your live Wilderness level and whether you are in **multi**, **singles** or **singles-plus**
  (Artio, Calvar'ion, Spindel).
- Which teleports still work at your depth: all teleports up to level 20, jewellery only up to 30,
  nothing above that.
- **Teleblock timer**, halved automatically when Protect from Magic was up as it landed.
- **Freeze timer** for bind, snare, entangle, ice rush, burst, blitz and barrage.
- A one-time warning when you cross a Wilderness level of your choosing.

### Loot tracker

A sidebar panel with, per boss: kill count, total value, value per kill, GP per hour, average and
fastest kill time, best drop and the top drops by value. Valuable drops above a configurable
threshold are announced in chat and by notification. Plus a quick prayer reference for all eleven
bosses.

---

## Supported bosses

| Boss | Prayer | Notes |
| --- | --- | --- |
| Callisto | Melee | Stomp special, multi |
| Artio | Melee | Singles-plus |
| Vet'ion / Vet'ion Reborn | Magic | Hellhounds, two phases, multi |
| Calvar'ion / Calvar'ion Reborn | Magic | Hellhounds, two phases, singles-plus |
| Venenatis | Melee ↔ Magic | Distance-dependent, spiderlings, multi |
| Spindel | Melee ↔ Magic | Distance-dependent, spiderlings, singles-plus |
| Chaos Elemental | Magic | Random style, unequips gear |
| Chaos Fanatic | Magic | "Burn!" special |
| Crazy archaeologist | Missiles | "Rain of Knowledge!" special |
| Scorpia | Melee | Healing guardians, offspring |
| King Black Dragon | Magic | Dragonfire |

Bosses are matched on their **NPC name**, not their id, so a cache re-index on Jagex's side cannot
silently break detection, and both phases of Vet'ion and Calvar'ion count as the same boss.

---

## Installing into your own RuneLite

You need a JDK installed (any modern one works — the build targets Java 11 bytecode) and an
internet connection the first time, so Gradle can fetch the RuneLite client jar.

### Option 1 — side-load the jar (best for personal use)

1. **Build and install in one command.** Open a terminal in this folder:

   ```bash
   ./gradlew installPlugin        # Windows: gradlew.bat installPlugin
   ```

   This compiles the jar and copies it straight into your RuneLite side-load folder, removing any
   older build of this plugin first so two versions can never load at once.

   | OS | Where the jar lands |
   | --- | --- |
   | Windows | `C:\Users\<you>\.runelite\sideloaded-plugins\` |
   | macOS / Linux | `~/.runelite/sideloaded-plugins/` |

   > **RuneLite only reads files ending in `.jar` from that folder.** Extracting this project into
   > `sideloaded-plugins` does nothing — the source has to be built into a jar first, which is what
   > the command above does. If you want the jar without installing it, run `./gradlew jar` and find
   > it in `build/libs/`.

2. **Turn on developer mode.** Side-loading only happens in developer mode. Open
   **RuneLite (configure)** from the Start menu (or run the launcher with `--configure` on
   macOS / Linux), and add this line to the **Client arguments** field:

   ```
   --developer-mode
   ```

3. **Start RuneLite.** "Wilderness Boss Helper" now appears in the plugin list with its own
   settings cog.

> Leave `--safe-mode` out of that field. Safe mode disables every non-core plugin, side-loaded
> ones included.

> If you launch through the **Jagex Launcher**, it starts RuneLite without going through that
> configuration screen, so client arguments do not reach the client. Use the standalone RuneLite
> launcher for side-loading, or go with option 3 below.

To update later: run `./gradlew installPlugin` again and restart the client.

**Did it load?** Check `<RuneLite dir>/logs/client.log`. A successful side-load logs a line naming
the jar. No such line means RuneLite never saw it: either there is no `.jar` in the folder,
developer mode is off, or safe mode is on.

### Option 2 — run it straight from the project (best while developing)

```bash
./gradlew run       # starts RuneLite with the plugin loaded and developer mode on
./gradlew build     # compile and run the unit tests
```

In IntelliJ IDEA: open the folder, let Gradle import, then run the `run` task or the
`WildernessBossHelperPluginTest` main class.

### Option 3 — publish it to the Plugin Hub

No developer mode, installs from inside the client, updates itself, and works with any launcher.
See below.

### Submitting to the Plugin Hub

1. Push this project to a **public** GitHub repository.
2. Edit `runelite-plugin.properties` — set `author` to your RSN or GitHub name and `support` to your
   repository's issues URL.
3. Fork [runelite/plugin-hub](https://github.com/runelite/plugin-hub) and add a file
   `plugins/wilderness-boss-helper` containing:

   ```
   repository=https://github.com/YOUR_USERNAME/wilderness-boss-helper.git
   commit=<the 40-character commit hash you want packaged>
   ```

4. Open a pull request. CI validates the build; a reviewer checks it for rule compliance.

`icon.png` (48x60) is picked up as the Plugin Hub listing icon;
`src/main/resources/panel_icon.png` is the sidebar button.

---

## Project layout

```
src/main/java/com/wildernessbosshelper/
├── WildernessBossHelperPlugin.java   plugin entry point, all event subscribers
├── WildernessBossHelperConfig.java   settings, grouped into six sections
├── WildernessBoss.java               boss data: names, prayers, minions, mechanics
├── ProtectionPrayer.java             the three overhead prayers plus their colours
├── BossTracker.java                  active boss, health, phases, minions, respawn learning
├── ThreatTracker.java                other players, gear value, targeting
├── ThreatPlayer.java                 one tracked player
├── EscapeTracker.java                Wilderness level, multi, teleblock and freeze timers
├── KillTracker.java                  kills and loot per boss
├── BossSession.java                  running totals for one boss
├── LootEntry.java                    one item type accumulated over a session
├── PlayerCompat.java                 reflective skull lookup (see below)
└── ui/
    ├── PrayerSwitchOverlay.java      the big prayer banner
    ├── BossStatusOverlay.java        location, boss and timer panel
    ├── ThreatOverlay.java            nearby player list
    ├── ThreatHighlightOverlay.java   tile markers over players
    └── WildernessBossHelperPanel.java sidebar loot panel
```

---

## Notes on client API compatibility

The project builds against `latest.release` of the RuneLite client. Two places deliberately guard
against API drift:

- **`PlayerCompat.isSkulled()`** reads `Player#getSkullIcon()` reflectively. That method changed
  return type between client releases (`SkullIcon` enum → `int`), and reading it reflectively means
  the plugin compiles and works against both shapes.
- **`onGraphicChanged`** uses the deprecated `Actor#getGraphic()`. If a future release removes it,
  swap the call for `actor.hasSpotAnim(id)` and check the ids in `EscapeTracker` directly — it is a
  one-line change.

### Dependency security warnings

IntelliJ's package checker (Mend.io) flags CVEs against `net.runelite:client` and everything it
pulls in — logback, gson, guava, protobuf, okhttp, okio, commons-lang3, commons-text. **None of
those ship with this plugin and none of them are fixable from here.**

`net.runelite:client` is declared `compileOnly`. Gradle uses it to compile against and then drops
it: the built jar contains this project's own classes and `panel_icon.png`, nothing else. At
runtime the plugin uses the libraries already inside the RuneLite client you launched, so the
versions that actually matter are whichever ones RuneLite ships. Keeping the client updated is what
resolves them; this build file has no say in it.

Do **not** try to silence the warnings with a `resolutionStrategy { force ... }` on those
coordinates. It would make the plugin compile against library versions the running client does not
have, which buys you `NoSuchMethodError` at runtime in exchange for no security benefit at all,
since nothing from that graph is packaged.

The one warning that was worth acting on was `junit:junit:4.12` (CVE-2020-15250 — `TemporaryFolder`
created world-readable directories). That one is a real dependency of this project, so the build
uses **4.13.2**, which carries the 4.13.1 fix.

### Extending the special attack warnings

Special attacks are currently detected from overhead text, which covers the Chaos Fanatic and the
Crazy archaeologist. Animation-driven specials (Callisto's stomp, Venenatis' web) are not included
because their animation ids need verifying against the live game rather than guessing — a wrong id
fails silently, which is worse than no warning.

To add one once you have confirmed the id: give `WildernessBoss` an `int[] specialAnimations` field,
then subscribe to `AnimationChanged` in the plugin and call the existing `warn(...)` when
`npc.getAnimation()` matches. Everything else — the warning banner, chat line and notification — is
already wired up.

---

## Licence

BSD 2-Clause. See `LICENSE`.
