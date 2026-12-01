# Changelog

Versions are annotated git tags (`vX.Y.Z`) on `main`; each one has a [GitHub release](https://github.com/icefoxj/claude-monitor/releases) with prebuilt images: the AtomS3R's since 1.0.0, the Tab5's since 1.3.0. Dates are release dates.

## 1.6.4 — 2026-12-01

### Fixed

- Tab5: tiles of sessions that had ended stayed on screen for days (closed VS Code windows among them), and with the six tiles taken a live session got none. The board's USB driver drops whatever arrives while its receive buffer is full, with no flow control, and at the hook bursts of a busy session (up to ~30 hooks and ~30 KB a second) the board, reading 512 bytes between two frames into an 8 KB buffer, lost lines: a lost `session_end` left a tile nothing would end, and a `session` line that lost a few bytes of its id made a second tile with the same name. Now:
  - the board's receive buffer is 32 KB, and each pass of its loop takes everything waiting (up to 25 ms) instead of one read; tested over the port at 59 KB/s for 20 s with sessions coming and going, no line lost (it does lose lines at 146 KB/s);
  - the daemon sends the `event` lines at 8 KB/s on average at most (`-EventBytesPerSecond`, bursts up to `-EventBurstBytes`; the rest skip the board but stay in `GET /events`, `events_skipped` in `GET /status`), so a flood of hooks cannot crowd out the session lines;
  - the Tab5's `STATUS` lists its tiles (`ids=`, and `slots=6`), and once a minute (`-ReconcileSeconds`) the daemon compares them with the live sessions; two checks in a row that disagree send every session again from `session_clear` on (`device tiles out of step` in the log, `tile_check` and `tile_resyncs` in `GET /status`);
  - a hook the daemon ignores no longer sends its `event` line for a session the board has no tile for: the board made a tile for it that nothing ended.
- The daemon's replies from the board (`status`, `version`, ...) are read up to the end of the line: a reply caught half-way lost its last fields.

## 1.6.3 — 2026-11-18

### Changed

- The mech theme's livery is yellow (#FFCC00) instead of orange (#FF7A1A), as the house palette of the author's projects is now black, grey and yellow: the panels' tabs, the title bands (the unit code knocked out in black), the icons' corner brackets and hazard slashes, the dashes, the usage page's projects and the theme switch's lamp. RUN (Claude at work) is now white, and so is the first lap of the work ring: in yellow it could not be told apart from HOLD's amber. The anime and LCARS themes keep their own oranges. The README's mech pictures were taken again on the board.
- The mech theme's warnings are red-orange (#FF5533) instead of amber (#FFC23A), which was too close to the new yellow: HOLD (usage limit), a limit getting full, the second lap of the work ring, the even-pace projection and the page's notices. Its fault red is a deeper #E8203A (was #FF4040) so the two stay apart. The other themes keep their colours.

## 1.6.2 — 2026-11-18

### Documentation

- Moving or renaming the repository folder: the daemon's scheduled task runs `Monitor-Daemon.ps1` by its full path, so after a move it no longer starts at logon and the hooks stop reaching the board with no error. The README (installing the daemon) and CLAUDE.md (Gotchas) now say to run `Install-MonitorDaemon.ps1` again from the new folder with the same switches, and to `idf.py fullclean` the firmware `build/` folders, which keep full paths too. No change to the firmware or the scripts; the images are 1.6.1's under a new version.

## 1.6.1 — 2026-11-18

### Changed

- The mech theme draws on black, like the other themes, instead of the Studio apps' graphite: the screen and the inside of its panels, tiles and icons are black, and the panels keep their outlines, orange tabs and chips. The Tab5's screen is black in every theme again (`themeBackground()` is gone). README pictures regenerated.

## 1.6.0 — 2026-11-18

### Added

- **Mech theme on the Tab5**, the house look of the author's other projects (their Windows "Studio" apps, their M5Stack HUDs, their printed liveries): graphite panels with 45° cuts and an orange tab on the cut corner, a title band with the unit code CM-01 knocked out of orange, hazard stripes, speed dashes, corner brackets, diamond lamps and the chamfered stroke font in capitals. Each tile is a panel with the project and a chip with the state (RUN, APPROVE, QUERY, FAULT, HOLD, READY, COMPACT) in the header and the tile's number and the clock in the footer; a red tile's outline blinks and hazard stripes run through its header. The icons are a round HUD in orange brackets: a reticle with a comet of lit segments running round the ring while Claude works (cyan drones with subagents, inward chevrons while compacting, the work time on a thin outer track), the whole ring lit around a big "!", "?", "X" or a check for the states that want you, flashing as they come up, and the ring draining around a pause sign for HOLD. The detail page, the usage page and the screensaver follow, laid out like the apps. Its sounds: a servo chirp and three two-tone alarm beeps for a permission; the house firmware's fault horn (880 Hz) and refusal blip for an error. No font files: the stroke font is drawn as polylines (`monitor-core`'s `mechfont.cpp`, the same glyphs as the other projects plus `# ( ) [ ] , ' " ! ? $`), so `CONFIG_MONITOR_MECH_THEME` only makes the theme selectable. The switch goes classic, anime, LCARS, galactic, mech; `theme mech` from the host, `POST /theme?name=mech` through the daemon; `mech-attention.wav` / `mech-failure.wav` replace its sounds in a local build.

### Changed

- Tab5: the screen behind the tiles takes the theme's ground (`themeBackground()`: black, graphite for mech) instead of always black.

## 1.5.0 — 2026-11-09

### Added

- The Tab5's usage page: a tap on the usage tile opens it, a tap goes back. Every limit at full size with a tick where an even pace would be, its reset as a clock time and where it ends up at the reset at the current pace (or when it runs out); the week as a chart, hour by hour, with the even-pace line and the projection; Claude Code's share of the weekly limit per project, this week and today, estimated from the token counts in Claude Code's transcripts; the plan and its extra usage. Protocol 8: the `usage` line carries `now=`, `windows=`, `plan=`, `extra=`, `history=` and `project=` (older boards skip them), and `view usage` opens the page.
- Daemon: the weekly limit's readings are kept in `usage-history.jsonl` (seeded from the log the first time), the account's profile is read every six hours for the plan, the extra usage comes from the usage poll, and a C# helper reads Claude Code's transcripts incrementally for the usage by project (`-NoProjectUsage` turns it off). `GET /usage` shows all of it.
- **Anime theme on the Tab5**, in the manner of 90s mecha anime control rooms: an orange HUD on black with chamfered frames, hazard stripes, seven-segment clocks and every state named in Japanese next to its English. A turning reticle while Claude works (処理, 並列 with subagents, 圧縮 compacting); panels with a big kanji for the states that want you, flashing as they come up (警告 WARNING, 質問 QUESTION, 異常 ERROR); 待機 STANDBY with its blocks running down; 完了 COMPLETE. Tiles get a number, the project, both captions and the clock, and a red tile's number blinks; the detail page, the usage page and the screensaver follow. The fonts are Noto (SIL OFL), cut to the characters the firmware draws by `tools/make-fonts.py` and embedded only where `CONFIG_MONITOR_ANIME_THEME` is set (the Tab5). The classic look is unchanged.
- **LCARS theme on the Tab5**, the consoles of 90s TV starships: pastel elbows framing each tile, a side bar of numbered blocks, the name at the end of the top bar, the state and the clock in a capsule at the end of the bottom one, elbows in the state's colour (blinking for a red one). A reactor column whose light runs to the chamber while Claude works (two smaller ones beside it with subagents, a side bar filling with the work time); a capsule with the word in black for the states that want you (ALERT / AUTHORIZATION REQUIRED, QUERY / INPUT REQUESTED, FAILURE / UNABLE TO COMPLY), STANDBY with its bars running down, COMPLETE / AWAITING INSTRUCTIONS. The detail page, the usage page and the screensaver follow. The font is Antonio (SIL OFL), embedded where `CONFIG_MONITOR_LCARS_THEME` is set (the Tab5).
- **Galactic theme on the Tab5**, the vector targeting computers of 70s space-opera films: yellow lines on black, corner brackets in the state's colour (blinking for a red one), the name and the boxed state in the header, a callsign (RED 01...) and the clock in the footer. The trench run while Claude works (ribs rushing at you under the targeting cross, two wingmen with subagents, the work time filling a line along the bottom); a reticle over the word for the states that want you (locked on: CLEARANCE REQUIRED; searching: QUERY; struck out: SYSTEM MALFUNCTION; clear: COMPLETE), a range countdown for HOLD. The detail page, the usage page and the screensaver follow. The font is Oxanium (SIL OFL), embedded where `CONFIG_MONITOR_GALACTIC_THEME` is set (the Tab5).
- **Theme switch**: the icon in the usage page's top-right corner has a stripe per theme, the one in use lit, and each tap moves to the next (classic, anime, LCARS, galactic, classic...); `theme classic|anime|lcars|galactic` does the same from the host and the board stores the choice (protocol 9; `STATUS` reports `theme=`; the cube answers `ERROR`).
- Daemon: `POST /theme?name=classic|anime|lcars|galactic`.
- **Theme sounds on the Tab5**: a red icon sounds in the theme's voice. LCARS: a red-alert klaxon (three rising whoops) for a permission, the computer's falling "unable to comply" for an error. Galactic: a targeting computer locking on (beeps closing in faster and higher, then a held tone), a power-down with a stutter. Anime: a HUD warning (three bursts of three high beeps), two buzzing wails falling. The classic theme keeps its two-note beeps. Switching themes plays the new theme's alert with the new screen. The sounds are synthesised (`monitor-core`'s `sounds.cpp`, host-tested), rendered into PSRAM the first time each plays. A WAV dropped in `firmware/tab5/sounds/` (`lcars-attention.wav`, `anime-failure.wav`, ...; uncompressed 8/16-bit, mono or stereo) replaces that sound in a local build; everything in the folder but its README is gitignored, so recordings never reach the repository or the releases.

### Changed

- Tab5: the app partition is 4 MB (`firmware/tab5/partitions.csv`, NVS where it was: a stored calibration survives; the image is 2.6 MB with the three themes' fonts) and the main task's stack 48 KB, since M5GFX copies each glyph of a smooth font onto the stack. Flash the three parts (or the merged image): the app no longer fits the old partition table.

### Fixed

- The `VERSION` line was cut at 256 bytes, which the Tab5's longer `features=` reached: it ended at `sha=` and lost `uptime=` and `reset=`. Both boards now format it into 512.
- Tab5: the tiles' boxes no longer flash once a second, which was worst with the LCARS theme's elbows. The names, clocks, the themes' frames and the usage tile were erased and drawn again on the panel every second. They are now drawn off screen, and only the pixels that changed since the last time reach the panel: a clock's tick sends its digits, and a box where nothing changed is left alone (`monitor-core`'s `screendiff.cpp`, host-tested).
- Tiles named after a subfolder (`memory`, `src`, ...) instead of the project. The `X-Claude-Project` header the hooks send arrives empty, so the daemon named a session after the `cwd` of the first event it saw, which follows the shell's `cd`: right when that was the session's start, wrong for every session already running when the daemon restarted. It now reads where the session started from the first `cwd` in its transcript.
- A session left idle no longer keeps the grey gear for hours. Claude Code now compacts a session that sat idle (54 minutes after its last answer, before the prompt cache expires), and sends the end of that compaction (`PostCompact`) only with the next prompt, so its tile showed "compacting" until you used it again. The daemon now ends a compaction when the subagent that runs it stops (it is the one `SubagentStop` without a matching `SubagentStart`) and puts the session back where it was: the green check for an idle session, the gear for a turn in progress. A compaction that sends nothing for ten minutes (`-CompactTimeoutMinutes`) ends the same way. Without the daemon the grey gear still stays until the next prompt.
- A daemon that starts (at logon, after a restart of its task) while the Tab5 is already running now clears the board's tiles before sending its own sessions, as it already did after reopening the port. Before, it only cleared them on a reconnect, so the tiles of sessions that ended while no daemon ran (or of a demo) stayed on screen next to the live ones until the board was reset. The same holds for a board that was still booting when the port opened and answered `version` only on a later try.

## 1.4.0 — 2026-10-22

The Tab5 keeps your Claude plan's usage on screen, as a tile next to the sessions or as a drifting screensaver when nothing happens, and shows what the Claude desktop app notifies (Cowork, scheduled tasks) as one more session.

### Added

- **Usage screensaver on the Tab5**: after ten minutes with every tile idle (or no session), a card with the Claude plan's usage, what `/usage` shows (the five-hour session, the week, per-model weekly limits: percentage, a green/amber/red bar, time left until the reset, age of the numbers), drifts slowly over the whole panel at a lower brightness and bounces off its edges, so nothing stays put on the screen. A tap, a state change or a new session brings the tiles back. It replaces the Tab5's switch-off after thirty idle minutes; the switch-off after thirty minutes without a host stays, and the cube is unchanged. `view saver` starts it at once; `STATUS` reports `screen=saver` and `usage=`.
- **Usage tile on the Tab5**: while the tiles are up, the plan usage takes the last cell of the grid, next to the sessions (the name band reads "Claude usage", the clock band the age of the numbers), so it is always on screen. Seven cells (six sessions and the usage) make a 4×2 grid, 2×4 standing. The rows take the largest of four sizes that fits the cell; the screensaver's card uses the same drawing (`monitor-core`: `usageview.h`, `drawUsageRows`).
- **The week by app**: the usage tile and the screensaver end with a row showing how the week's usage divides between Claude Code, chats and Cowork (a bar in one colour per app and a legend), from the account poll's breakdown, sent as `split=` in the `usage` line.
- **Claude Desktop**: its Code tab already fired the same hooks; with `-DesktopNotifications` the daemon also reads the desktop app's Windows notifications (the Action Center's `wpndatabase.db`, read-only, through the system's `winsqlite3.dll`, every three seconds) and shows them as a session called "Claude Desktop": the red sign and the Tab5's beep for one that needs you ("Scheduled task needs your approval"), the green check for the others, the notification's text in the tile's inspector. The red sign goes when the notification leaves the Action Center, when the Claude window has been in front for three seconds, or after `-DesktopWaitMinutes` (30); the tile goes `-DesktopLingerMinutes` (10) later. The installer passes the switch on. Chats have no live signal; the week by app shows their share.
- Protocol 7: `usage <source>\tage=<s>\tlimit=<label>|<percent>|<seconds to reset>|<severity>...\tsplit=<app>:<percent>|...`, sent only to a board that lists `usage` in `features=` (`monitor-core`: `usage.h` with `parseUsage`, host-tested; `screensaver.h` with `UsageSaver`).
- Daemon: `POST /statusline` takes Claude Code's status line input (its `rate_limits` carry the session and the week for Pro and Max plans) and answers with a status line (model, context, `5h 27% (resets 14:00)`, `7d 4%`); `-AccountUsage` also polls, every five minutes and without blocking the loop, the endpoint Claude Code's `/usage` reads, with the access token from `~/.claude/.credentials.json` (undocumented; the token goes only to api.anthropic.com and is never logged). `GET /usage` shows the numbers, their source and the last poll's outcome. The installer passes `-AccountUsage` on. The VS Code extension does not run status lines, which is why the second source exists.
- README: the screensaver and Claude Desktop sections, the screensaver's picture, and a dashboard picture with five sessions and the usage tile (`tools/Make-ReadmeImages.ps1` captures both with made-up numbers).

### Fixed

- Tab5: the main task's stack is 16 KB (`CONFIG_ESP_MAIN_TASK_STACK_SIZE`). The 3.5 KB default had no room left: with the screensaver added, laying the tiles out again overflowed it ("Stack protection fault") and the board rebooted.
- The daemon's scheduled task starts `pwsh` through `conhost.exe --headless`. With Windows Terminal as the default terminal (the Windows 11 default), `-WindowStyle Hidden` did not hide anything: each logon left a Terminal window titled `pwsh.exe` on screen, and closing it killed the daemon (task result `0xC000013A`), after which the hooks went nowhere until the next logon. Since stopping the task now ends only that conhost, the daemon leaves on its own when its launcher is gone, and the installer waits for it (stopping an older instance by its command line) before registering again. Re-run `Install-MonitorDaemon.ps1` to pick this up.

## 1.3.0 — 2026-09-26

Second board: the **M5Stack Tab5** (ESP32-P4), with a tile per Claude Code session. On the host, the daemon now sees permission approvals as they happen.

### Added

- **M5Stack Tab5** (ESP32-P4, 5" 1280×720 touch panel, BMI270, speaker), `firmware/tab5`, with prebuilt images in the release (bootloader at `0x2000`). One tile per live Claude Code session, up to six, the screen split by their number (1, 2, 2×2, 3×2); each tile carries the session's name above the icon (the project's folder, `#1`/`#2` when two sessions share a project, or a nickname from the daemon's `projects.json`) and a clock below it with how long the current icon has been up. Tap a tile for its detail page: icon, name and clock next to the **hook inspector**, every field of the session's last hook event with its age plus a history of the previous ones; tap again to go back. A two-tone beep from the speaker when a red icon appears (rising for `!`, falling for `X`). The whole display turns with gravity in 90° steps like a tablet, calibrated per unit with `calibrate rot=<upright now> sign=<±1>` (stored in NVS); a tap wakes a screen that switched itself off. With no session lines (a manual test, the no-daemon hooks) a single tile follows the same words as the cube. Verified on a unit with ESP32-P4 rev v1.3 and an ST7121 panel: the USB-C is the P4's USB Serial/JTAG, so it enumerates like the AtomS3R and flashes without a button; the panel needs PSRAM at 200 MHz, which ESP-IDF 5.5 only offers with `CONFIG_IDF_EXPERIMENTAL_FEATURES` (set in `sdkconfig.defaults`).
- **Approval detection**: the daemon learns each session's `claude.exe` from the hook's TCP connection and watches its child processes in snapshots of the process table (`NtQuerySystemInformation` through a small C# helper, about 20 ms), twice a second while a permission is pending or a tool was just called, every two seconds otherwise. A tool process starting under a session showing the red sign means the permission was approved, so the gear returns within about half a second instead of when the tool ends (measured before: median 73 s of red per approval, 90th percentile 260 s). A session whose process is gone is dropped at once. `GET /status` shows `process_watch` and `process_pids`. Windows only; elsewhere the daemon keeps to the hooks.
- **EXT badge**: a blue disc reading "EXT" at the bottom right of the icon while a process started by a tool is alive (a build, a test run, a shell command), driven by the same snapshots through `tool_start` / `tool_stop`.
- Protocol words, `kProtocolVersion` now 6: `version` (2) answers with one `VERSION` line identifying hardware and firmware (board the image was built for, model M5Unified detected, chip and revision, cores, flash size, firmware, ESP-IDF and M5Unified versions, protocol, `features=`, build time, ELF SHA prefix, uptime, reset reason), also sent once at boot; `event <name>\tkey=value…` (3) carries a whole hook event, sent only to a device whose `features=` lists `events`; `tool_start` / `tool_stop` (4); `session <id>\tlabel= state= subagents= tool= project=`, `session_end <id>`, `session_clear` (5), sent only to a device that lists `sessions`; `screenshot` and `view grid` / `view detail <id>` (6): the Tab5 dumps its display as text lines and opens a page on request, what a tap does. The AtomS3R lists no features, answers `ERROR` to `screenshot` and ignores `view`.
- Hooks: `PreToolUse` for every tool (→ `processing`; `AskUserQuestion` still → `question`), `PostToolUseFailure` (→ `processing`; a failed tool used to leave the red sign until the next event) and `PostToolBatch` (→ `processing`). Fourteen identical HTTP hooks, each sending the project root in an `X-Claude-Project` header (`${CLAUDE_PROJECT_DIR}` with `allowedEnvVars`).
- Project per session: the daemon names each session after its root folder (or `projects.json`, `{ "root": "name" }`), adds `project=` and `project_root=` to every event and shows it in `GET /status`. `cwd` is only a fallback now, since it follows the shell's `cd`.
- Daemon: forwards every hook event with all its fields (flattened one level, values cut at 160 characters), keeps the last 50 for `GET /events`, and `-LogEvents` appends each raw payload to `hooks.jsonl`; reads the device's `VERSION` whenever it opens the port (`device_info` in `GET /status`, `GET /version` asks again) and retries every 10 s until a booting device answers; the port is opened as UTF-8.
- `tools/Get-Screenshot.ps1` turns a Tab5 `screenshot` into a PNG (setup lines, a wait, a crop, a scale), and `tools/Make-ReadmeImages.ps1` regenerates every picture of the README from the board.
- README: a picture of every icon and overlay, the six-tile dashboard and the detail page (`docs/images/`), a description of what the project does, and the installation as numbered steps for both boards.
- `monitor-core`: `Orientation` (90° steps with hysteresis and hold time, host-tested), `calibration.h` (the NVS record, shared by both boards), `EventLog` and `EventView` (the hook inspector), `screenshot.h`.

### Changed

- Release assets are named per board: `claude-monitor-<board>-vX.Y.Z{,-merged,-bootloader,-partition-table}.bin` (up to 1.2.0 the AtomS3R's bootloader and partition table were plain `bootloader.bin` / `partition-table.bin`). CI builds both boards on every push.
- The installer stops a running daemon before re-registering the task; the old arguments used to stay in force.
- `LineParser` drops an over-long line whole instead of letting its tail through as a stray word.

### Fixed

- Timers follow real time: the boards count the 33 ms frames that really went by and hand that to `Ui::tick`, so the work ring, the link timeout, the auto-off and the Tab5's clocks no longer run slow when drawing a frame takes longer than a frame (the cube's ran a little slow; the Tab5's big gear made its clocks run at half speed).

## 1.2.0 — 2026-09-10

### Added

- Overlays on a band around the icon: an elapsed-work **ring** while Claude works (one lap per ten minutes: yellow, amber, red), one **dot per live session** when two or more Claude Code sessions are open (coloured by each session's state), and a **hollow grey mark** when the host's heartbeat stops.
- Heartbeat: the daemon sends `ping` every 30 s; once the device has seen one, a minute of silence dims the screen and shows the mark. Hosts that never ping (the no-daemon variant) are unaffected.
- Screen policy: off after thirty minutes idle or thirty minutes without a host, back on at the next state change; the button wakes it as well as toggling it.
- Runtime orientation calibration: `calibrate rot=<0-3> sign=<1|-1> offset=<deg>` / `calibrate reset` over the protocol, `POST /calibrate?…` on the daemon, stored in NVS on the device. No rebuild per unit any more.
- `STATUS` reports `fw=` (app version), `board=`, the calibration in effect (`sign=`, `offset=`), the session codes, `link=`, `work=` (seconds of processing this turn) and `screen=`.
- Daemon: `sessions <codes>` to the device, per-session project folder in `/status`, and dead-session detection: a `processing`/`compacting` session whose transcript has not changed for `-DeadSessionMinutes` (15) is dropped instead of lingering for four hours.
- Host tests for `protocol.cpp` and `tilt.cpp` (`tests/host/`, plain C++17, `run.sh` / `run.ps1`).
- CI (GitHub Actions): host tests and firmware build on every push; on a tag, the four images are attached to the release and the **web flasher** (ESP Web Tools on GitHub Pages, https://icefoxj.github.io/claude-monitor/) is published. The flasher writes the three parts at their offsets, so a stored calibration survives an update; the merged image in the release erases the NVS partition (it pads the gap over it), which the README now says.

### Changed

- `Icons` no longer pushes the canvas from each icon; the state machine composes icon, overlays and then `push()`. Arcs use a segment every 6°, so a full ring is round.
- `Ui::apply` returns whether the state changed; the work timer and the subagent count reset together when a turn ends.

## 1.1.0 — 2026-09-10

### Added

- Three states and their icons: `error` (red circle with a cross, pulses on entry), `paused` (amber hourglass, animated: the sand runs for 12 s, the glass turns over, the sand settles) and `compacting` (grey spinning gear).
- Subagent counter: `subagent_start` / `subagent_stop` over the protocol; while it is above zero the processing gear is drawn smaller with a counter-rotating satellite gear. `STATUS` reports `subagents=`. The counter resets whenever the turn ends.
- Host daemon `host/Monitor-Daemon.ps1` (PowerShell 7): keeps the serial port open, receives Claude Code hook events as HTTP POSTs on `http://localhost:47831/hook`, keeps one state per session and shows the most urgent one, counts subagents across sessions, re-sends everything when the device reappears, frees the port on request (`POST /release`) for flashing, and logs every event with a millisecond timestamp. `host/Install-MonitorDaemon.ps1` registers it as a hidden logon task on Windows.
- Hook coverage: `StopFailure` (`rate_limit` → hourglass, everything else → error), `PreCompact` / `PostCompact`, `SubagentStart` / `SubagentStop`; `Notification` types `elicitation_dialog`, `elicitation_url_dialog` and `agent_needs_input` show the blue `?`, `quota_auto_resume_stale` the red `!`, `quota_auto_resume_fired` the gear and `quota_auto_resume_disabled` the red cross.
- `sdkconfig.defaults` (target `esp32s3`, 8 MB flash) so a fresh clone builds without menuconfig.

### Changed

- Repository split into `components/monitor-core` (protocol, icons, tilt filter, state machine, all board-independent; icons scale with the canvas size) and `firmware/atoms3r` (board wiring only), ready for a second board.
- The documented hook configuration is now twelve identical `"type": "http"` hooks pointing at the daemon; the previous one-process-per-event variant is kept as the no-daemon option.
- `Send-ClaudeState.ps1` hands the state to the daemon when it is running and only writes to the port itself when it is not; it accepts the new states and the two subagent words.

## 1.0.0 — 2026-09-10

First release.

- States `processing` (spinning yellow gear), `waiting_user` (red sign with an exclamation mark), `question` (blue sign with a question mark, for `AskUserQuestion`), `idle` (green check) and `off`, plus the `status` query.
- The two "look at the terminal" signs pulse three times when they appear.
- Continuous auto-rotation from the BMI270 accelerometer: the static icons turn smoothly with the cube at any angle, and hold still when it lies flat.
- The button under the screen toggles the display.
- Hooks for `SessionStart`, `UserPromptSubmit`, `PreToolUse` (`AskUserQuestion`), `PostToolUse`, `Notification`, `Stop`, `StopFailure` and `SessionEnd`, each running `host/Send-ClaudeState.ps1` (Windows) or an `echo` to the port (Linux/macOS).
- ESP-IDF 5.5.0, M5Unified 0.2.21, M5GFX 0.2.28. CC BY 4.0.
