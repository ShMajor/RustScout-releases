# RustScout

A Windows companion app for **Rust** — the live map, world events, smart devices, Discord
alerts, and a raid calculator that tells you the cheapest way in.

**[⬇ Download the latest release](https://github.com/ShMajor/RustScout-releases/releases/latest)**

> RustScout is an **unofficial, community-developed** application. It is **not affiliated
> with, endorsed by, or sponsored by Facepunch Studios**. It runs entirely outside the game
> and talks to a server's Rust+ companion API — the same websocket API the official mobile
> app uses — showing only what a paired player is already entitled to see. It never reads
> game memory, injects code, touches Easy Anti-Cheat, or automates input.

---

## Install

1. Download **`RustScout.exe`** from the [latest release](https://github.com/ShMajor/RustScout-releases/releases/latest).
2. Double-click it.

That's the whole install. It's a single self-contained file (~64 MB) with everything built
in — no .NET runtime, no installer, no admin rights. Put it wherever you like.

**Requirements:** Windows 10 or 11 (64-bit), and **Google Chrome** for the one-time Steam
sign-in during pairing. If you use Edge, Brave or another Chromium browser instead, set the
`CHROME_PATH` environment variable to point at it.

### Windows will warn you the first time

Because the app isn't code-signed (certificates cost a few hundred dollars a year, which is
hard to justify for a free hobby project), Windows SmartScreen shows a blue
**"Windows protected your PC"** box.

Click **More info** → **Run anyway**.

This is expected, and it only happens once per download.

---

## Getting connected

Click **"Pair with a server…"** in RustScout and it handles the rest:

1. It sets up push credentials (first run only, takes a few seconds).
2. A Chrome window opens on Steam's own site for you to sign in. **RustScout never sees
   your password** — the login happens entirely on steamcommunity.com.
3. In Rust, press **ESC → Rust+ → Pair With Server**.
4. RustScout receives the pairing, saves a profile named after the server, and connects.

Every server you pair with is saved, so after the first time you just pick it from the list.
Later pairings usually skip the Steam step until the token expires (about two weeks).

---

## What it does

**The map** — the server's real map with zoom and pan, showing you, your teammates, named
monuments, vending machines, and live events (Cargo Ship, Patrol Helicopter, CH-47) at
accurate positions. The in-game lettered grid is overlaid, so a "K10" callout means the same
thing in RustScout as it does in voice chat.

**World events** — detects Cargo Ship, Patrol Heli and CH-47 arriving and leaving, with the
direction and grid square they entered from, plus how long they've been gone. It works out
whether the Deep Sea is open (Rust+ doesn't report this) and tracks the three-hour window.
It also learns each event's rhythm on your server and predicts the next spawn.

**Smart devices** — pair switches, alarms and storage monitors. Toggle switches remotely,
read TC upkeep and storage contents, and group devices for bulk on/off.

**Cameras** — CCTV, drones and auto-turrets by ID, with pan/tilt/zoom and fullscreen.

**Discord alerts** — webhook notifications for offline kills, world events, alarms and
teammate deaths. Ping targets are saved under friendly names so nobody has to type mention
syntax, and you can paste several people's Discord IDs at once to make one squad target.

**Team chat commands** — `!time`, `!pop`, `!events`, `!wipe`, `!cargo`, `!heli`,
`!chinook`, `!deepsea`, `!recycle <item>`, `!raid <target>`, answered straight into team
chat. Optional automatic translation of incoming chat.

**Raid calculator** — the cheapest way into a target, including the cheapest *mix* of
explosives rather than assuming one type (an armored door is 2 C4 + 30 explosive ammo, not
3 C4). Damage is modelled from the target's material profile and the delivery method, so a
*planted* propane bomb correctly takes 8 to break an armored door where a *catapult-launched*
one takes 5.

**"Have I got enough?"** — list what you're actually carrying and what's in your way, and it
tells you whether it's enough, which order to break things in, and what you'll have left over.

**Recycler** — output for 682 items, monument or safe-zone, showing the guaranteed floor and
the chance-based top-up separately instead of a misleading average.

**Crossbreeding planner** — the best crops your genes can breed and exactly how to get there.

**Shops** — every vending machine's sell orders in one searchable list with prices, stock and
grid square.

---

## Known limits in this release

This is an early build shared with a small group. Things worth knowing up front:

- **The map is still being worked on.** It's usable, but the layout and some of the overlay
  polish are unfinished and will change in coming releases.
- **Some features need you to be in a team.** Teammate positions, team deaths and team chat
  commands all depend on the game's team system, so solo play shows less.
- **Chat translation sends text to Google.** It uses Google Translate's free public endpoint,
  so translated messages leave your machine. It's off unless you turn it on, and because the
  endpoint is unofficial it may stop working without warning.
- **The app isn't code-signed**, hence the SmartScreen warning above.
- Windows only, 64-bit.

---

## Your data stays on your machine

RustScout stores everything under `%LOCALAPPDATA%\RustScout` and makes no network
connections other than to the Rust+ server you configure — plus Google, Steam and Facepunch
during pairing, and Google Translate if you enable translation.

Your Rust+ player token, Steam auth token and Discord webhook URL are encrypted at rest with
Windows DPAPI, tied to your user account. Copying those files to another machine makes them
unreadable by design. Tokens are never written to logs or shown in the UI after entry.

**Treat your Rust+ player token like a password.** Anyone who has it can see your team's
positions and control your paired smart devices.

**To uninstall:** delete `RustScout.exe` and the `%LOCALAPPDATA%\RustScout` folder. Nothing
is written to the registry and nothing is installed system-wide.

---

## Something broken?

Open an [issue](https://github.com/ShMajor/RustScout-releases/issues) and include:

- the version shown in the RustScout window title,
- what you were doing when it happened,
- the relevant log from `%LOCALAPPDATA%\RustScout\logs\` if you can.

Logs never contain your player token or webhook URL, so they're safe to paste.

---

## License

MIT — see [LICENSE](LICENSE). Third-party components are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
