# Changelog

All notable changes to this project will be documented in this file.

Reconstructed from this repository's git history: each release lists the
feature and fix commits it carried. Version bumps, screenshot additions
and CI syncs are left out.

## [2.1.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [2.1.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [2.1.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved per size and level, and the
  streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [2.0.9] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [2.0.8] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [2.0.7] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [2.0.6] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [2.0.5] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [2.0.4] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [2.0.3] - 2026-11-18

### Changed
- Picks up game-common 1.17.0, which now redraws the board through the
  game screen (the fix of 2.0.2 moves there; nothing changes on screen).

## [2.0.2] - 2026-11-18

### Fixed
- A long press on an empty cell shows the selection at once.

## [2.0.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [2.0.0] - 2026-11-05

A major version: Tatami is now a different game. Saves and the 4×4 size
from 1.x do not carry over.

### Changed
- Tatami is now the real Tatami number puzzle instead of a domino tiling.
  The grid is cut into straight mats N cells long; every mat holds each
  digit 1..N once, every row and column holds each digit equally often,
  and equal digits never touch by a side. The old game had only two
  possible tilings per grid size, so every puzzle looked alike, and its
  Hard level could only be finished by trial and error.
- Sizes are 6×6 and 9×9 (digits 1–3) and 8×8 (digits 1–4). A 4×4 size
  saved by 1.x falls back to 6×6.
- Every puzzle has exactly one solution and is solved by logic alone.
  Easy needs only the basic deductions; Medium also needs counting the
  mats that cross a row or column; Hard shows fewer digits and needs more
  of that counting. Puzzles take at most a few hundredths of a second to
  build on a computer and show a progress bar when they take longer.
- Digits are entered from a number pad, with pencil-mark notes, Erase,
  Check, Hint and Undo, like the other number puzzles. The win is checked
  against the rules, not against a stored answer.
- Reveal moved to the ☰ menu.
- A saved 1.x game is not loaded: a new puzzle starts instead.
- Today's Daily Challenge grid is a new one.

## [1.4.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.4.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.4.0] - 2026-11-04

### Changed
- New game and opening the game each build one puzzle instead of two: the
  board used to generate a puzzle on creation that the screen then replaced
  (or that a saved game overwrote). Today's Daily Challenge grid is a
  different one than with 1.3.3.

## [1.3.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.3.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.3.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.3.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.2.0] - 2026-10-30

### Changed
- Redesigned play screen: the board is larger, filling the room the controls
  leave, with a full-width action bar under the status line and a single
  frame around the board.
- A domino is drawn as a bar joining the centres of its two cells, with a dot
  on each end. It used to be a bar along their shared edge, which read as a
  wall between the cells, the opposite of a domino.
- The rules describe this game. They used to describe a different puzzle
  (numbers 1 to N, 1×3 dominoes); they now explain the cross-joint rule and
  how to join, move and remove dominoes.
- The status line reads "6×6 · Medium · Dominoes: 4/18" and wraps in
  landscape instead of being cut off. The selected cell is shaded on the
  board, so the status no longer spells out "tap adjacent cell to connect".
- The title-bar menu shows "Difficulty: …" (was "Diff: …"), like every other
  game.
- Once the puzzle is solved (or revealed), the action bar shows "New game" in
  place of Undo/Clear/Reveal, so the next round no longer needs the menu.

### Fixed
- A given domino could be overwritten: selecting one of its cells and tapping
  a neighbour re-paired it, breaking the clue.
- The grid's right and bottom border lines were drawn past the board's edge.

## [1.1.15] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.


## [1.1.14] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.1.13] - 2026-08-05

### Added
- Add ES and DE translations

### Changed
- Add issue/PR templates and CONTRIBUTING.md

## [1.1.12] - 2026-08-04

### Changed
- Symlink common/ to shared game-common

## [1.1.10] - 2026-07-29

### Fixed
- Drop deprecated name field from _meta.lua

## [1.1.7] - 2026-07-28

### Changed
- Add GPL-3.0 LICENSE

## [1.1.4] - 2026-07-21

### Changed
- Correct README to describe the actual rule and controls

## [1.1.3] - 2026-07-21

### Added
- Own translations locally instead of via game-common

### Fixed
- Correct cross-junction rule, replace retry loop with constructive pinwheel generator

## [1.1.1] - 2026-07-15

### Added
- Adopt TitleBar header, sync common/ with game-common

### Changed
- Remove ../game-common/ fallback from package.path

## [1.1.0] - 2026-07-08

### Added
- I18n FR/EN translation + bump to 1.1.0
