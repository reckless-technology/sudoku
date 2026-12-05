# CLAUDE.md

Guidance for Claude Code in this repository. The README is the long-form reference: using it, how it solves, the
window, building, tests.

Reckless Sudoku: a Sudoku solved by deduction, a step at a time, C++20, its window on reckless-toolkit (a git subtree at
`external/reckless-toolkit`, built with its GUI on, its suites, its audio device layer and ASIO off). A public
repository under the GNU General Public License version 3 or later (`LICENSE`). It began as a C# program in 2008; the C#
is in the history, with the solver's design and its puzzles carried over.

## Working practice

The core rules (naming, formatting with clang-format 22.1.8, commit identity, issues and branches, pushing) are loaded
from `~/.claude/CLAUDE.md` and are not repeated here. Skills that apply: `reckless-working-practice`, `reckless-app`
(its CI jobs, packaging and update check), `reckless-releases`.

## Before you...

| Before you... | Read |
|---|---|
| change a technique, the solver's order or a step description | "Layout" below, and `README.md`, "How it solves" |
| change CI, packaging or the puzzle bank | `README.md` and the `reckless-app` skill |
| cut or promote a release | the `reckless-releases` skill; a tag or publication needs Jonny's word |
| pull the toolkit in | `tools/toolkit-pull.sh`; never edit `external/reckless-toolkit/` |

## Layout

- `src/solver/` (`sudoku_solver`, no toolkit): `Grid` (values and candidates), `Step` and `Technique`, the techniques in
  `techniques/` (each returns its first deduction without changing the board), `Solver` (simplest first, starting again
  after each step), `CountSolutions` (`brute_force.h`, the search that checks a puzzle), `puzzle_file` (`.sud` bytes and
  text), `puzzle_bank` (the Sudoku Exchange bank's four files of 100-byte records, a record read by its index), `Game`
  (the givens, the steps, the clashes, undo; every change to the givens rebuilds the board from them).
  The descriptions are what the window shows: change one and its tests change with it.
- `src/app/` (`sudoku_gui`, `RecklessSudoku`, `sudoku_render`): `Controller` (the window's state and every message, no
  toolkit), `BoardView` (draws a `BoardPicture`, the lit step's `Step::reasons` ringed: the marks a technique read, the
  values that rule out a single's other choices; clicks, the right-click digit menu, the keys), `SidePanel` (headline,
  message, plates, steps list), `MainView` (the series' header with the company mark over the board and the panel),
  `menus`, `AboutView`, `settings_file` (`reckless-technology/sudoku/settings.json`), `puzzle_bank_folder` (the bank
  beside the executable, in the bundle's Resources, or in `share/reckless-sudoku` for the .deb; New puzzle's source),
  `theme.h` (the Reckless dark look: cream ink, amber accent, Noto Serif, Monaspace Xenon for the pencil marks).
- `tests/solver/` (`sudoku_solver_test`): every puzzle in `puzzles/` solved with every step held to the solution, every
  technique called directly on every board on the way and held to it, built patterns for those no puzzle needs; and the
  Sudoku Exchange sample (`puzzles/sudoku_exchange`, public domain, its README says where from), 2,250 rated puzzles a
  test each, the easy and medium bands held to the techniques their ratings allow. The whole bank (893,916 puzzles)
  solves; a change to the solver's order or its techniques is checked against the sample, and against the bank by hand
  when it could matter.
  `tests/app/` (`sudoku_app_test`): controller, menus, new puzzles from the bank (the sample standing in for it),
  settings file, views painted and driven.
- The whole bank ships with every package (89 MB; `cmake/sudoku_puzzle_bank.cmake` fetches it pinned by commit and
  SHA-256, `packaging/stage.py` refuses a tree without it); the notices credit it (`tools/third_party_notices.py`).
- `assets/icon/`: the icon at every size, drawn by `sudoku_render <out.png> icon <size>` and packed by
  `tools/make_icon.py` (Pillow); change the drawing (`render_main.cpp`'s `RenderIcon`), run the script, commit what it
  writes - never edit a render.
- The version is `MAJOR.MINOR.BUILD` from the nearest `vMAJOR.MINOR` tag (`cmake/sudoku_version.cmake`); 0.0.0 with no
  tag reachable.

## Rules

- **File and directory names are lower_snake_case**; classes and functions PascalCase, members `snake_case_`,
  constants `kPascalCase`; `/** */` on declarations with `@param` and `@return`, `///<` on members; comments and
  documents describe the code as it is.
- **CI runs on GitHub's hosted runners**, as a public repository must, and fetches nothing of its own: the toolkit's
  files are a subtree here.
- **The toolkit is pulled, never edited here**: `tools/toolkit-pull.sh` brings its head in, and an edit here would be
  invisible to the toolkit and to the three other products that share it.
- **Every new behavior gets a test**, and the solver's soundness is held by the puzzle and technique suites, which must
  stay green: a step that strikes a solution's candidate is a bug, never a flaky test.
- **No releases, tags or promotions without Jonny's word.**
