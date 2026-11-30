### [Unreleased]
- Add `SPONSORS.md` to thank supporters
- Add a collapsible README table of contents and move examples to `EXAMPLES.md`, including four additional examples and release packaging

### 1.3.14 - 18.11.2026
- Add Python 3.16 pre-releases to the test and lint CI matrices
- Preserve companion files when deletion of the main file fails
- Document companion protection checks after main-file deletion and the absence of rollback on integrity aborts
- Move README trade-offs to `TRADEOFFS.md`, including companion protection checks, and include it in release documentation
- Use regex matching exclusively for protection checks in regex mode, including companions
- Disable implicit long-option abbreviations; accept only explicitly defined options and aliases, as documented in `TRADEOFFS.md`
- Reject combined short options while preserving attached values, with regression tests for dry-run, help and version prefixes; document the rule in `TRADEOFFS.md` and `DESIGN_DECISIONS.md`
- Fix invalid quoting in Zsh completion option definitions
- Preserve spaces and glob characters in directory names during Bash completion
- Clarify that `--last` uses the selected age source, including filename timestamps and folders
- Honor explicitly supplied empty protection patterns in regex mode, including companions
- Preserve fractional max-age limits when comparing file ages
- Parse size limits without losing integer-byte precision through floating-point conversion
- Document acceptance of overflowing max-age values as an infinite age limit in `TRADEOFFS.md`
- Resolve release build paths independently of the caller's working directory
- Create the executable destination directory before running the Linux installer
- Complete following options when optional Bash completion arguments are omitted
- Mark optional option arguments as optional in Zsh completion specifications
- Fix the quoted backup-file example to use a glob pattern in README and man page
- Refuse existing lock-file symlinks instead of following them when acquiring the lock
- Handle lock-file cleanup errors without masking an earlier failure status
- Round fractional minimum-size thresholds up while keeping max-size limits rounded down
- Use an architecture-independent timestamp sentinel for retention selection
- Write argument-error usage and hints to stderr instead of the list-output stream
- Require a value when `--age-type` is specified; retain `mtime` as the default when the option is omitted
- Document the Bash completion argument-order limitation in `TRADEOFFS.md`
- Clarify in README that periods without matching files do not count towards retention limits
- Abort release builds on documentation copy errors instead of silently producing incomplete packages
- Preserve backslashes and surrounding whitespace in the README and manpage pipeline examples
- Document repeated reporting and counting of shared companion files in dry-run as a trade-off
- Reject companion replacement paths containing platform-specific directory separators before processing files
- Report anchored glob patterns as argument errors before processing files
- Refuse release builds before modifying files when the source backup name is already occupied
- Process companion deletions in sorted path order and document non-atomic deletion of main files, companions and symlinks
- Log protection decisions without evaluating retention timestamps for excluded files or folders
- Document escaping equals signs in folder time-source paths, with an example in README and manpage
- Exclude the reserved lock filename before protection logging and statistics, including when locking is disabled
- Document that "found" statistics count unprotected entries remaining after exclusions
- Clean up temporary RPM conversion directories on failure and run alien as root
- Omit the logo from packaged README copies while retaining it in the repository README
- Replace remaining Markdown markers with roff formatting in the manpage

### 1.3.13 was withdrawn. Due to GitHub release immutability, it was published as 1.3.14.

### 1.3.12 - 15.11.2026
- Fix `--list-only ''` deleting files instead of listing them, including option validation and clean output with `--dry-run`
- Fix deletion totals to count successful deletions including companions and symlinks, and label simulated totals with `Dry-run:`
- Fix swapped petabyte (`P`) and exabyte (`E`) units in size formatting
- Protect the lock file from companion deletion even with `--no-lock-file`
- Create the lock file atomically to prevent concurrent runs from passing the lock check

### 1.3.11 - 13.11.2026
- Add `--delete-symlinks directory|system` to remove links after successful file and companion deletion, with dry-run support, depth-zero or recursive search, directory-symlink traversal with loop detection, shared symlink-companion handling, shell completions and documented search limitations

### 1.3.10 was withdrawn. Due to GitHub release immutability, it was published as 1.3.11.

### 1.3.9 - 11.11.2026
- Support negative timestamps, round timestamps to whole seconds, and use `None` for unavailable timestamps excluded from sorting and decision output
- Handle regex errors in filename timestamp formats with one WARN per affected file instead of aborting the run
- Reject filename timestamp formats containing `%Z` with one WARN per run; retain numeric `%z` offsets and escaped `%%Z` literals
- Add `--age-type 'filename=<format>'` to extract timestamps using Python date/time formats, including folder time sources and shell completions; warn and ignore names without a valid timestamp
- Resolve folder time-source paths relative to each folder and reject absolute or out-of-folder paths
- Abort before deletion with exit code 2 for invalid time sources
- Restore the original `retentions.py` after release builds, including failed builds
- Document short-lived `fix/*` branches from `master` and major/minor/patch version selection in the release policy
- Pinned GitHub Actions lint, test, and release workflows to Ubuntu 24.04 to preserve Python 3.9 CI compatibility

### 1.3.8 - 25.10.2026
- Log deletion failures as ERROR instead of WARN, including companion files
- Sort files with equal timestamps by filename in ascending order for deterministic retention and limit selection
- Added `ROADMAP.md` with the planned inline retention intervals
- Improved README wording, option-table spacing, and quality assurance documentation, including AI-assisted security and code review
- Enforce Ruff lint and formatting checks in CI and fix parser-test formatting
- Cleaned up duplicate and unused dependencies and setup steps in the test and release workflows

### 1.3.7 - 11.10.2026
- Update to support the official released Python 3.15
- Included Bash and Zsh completion files in the tar.gz and ZIP release archives
- Corrected the Linux installer filename in the README to `retentions-<version>.linux.install`
- Corrected the man-page usage line to require `path` and `file_pattern` and the year conversion to 365 days
- Switched CI to stable Python 3.15 and moved the Codecov upload to the Python 3.15 job
- Run lint and tests before building a release
- Updated the documented Python test range to 3.9 through 3.15 and noted Python 3.10's upstream end of life in October 2026 while retaining Python 3.9+ compatibility
- Clarified Python 3.9 support in the README, distinguishing upstream end of life from continued maintenance by some distribution vendors and recommending a Python installation that receives security updates
- Updated `RELEASE_POLICY.md` to document the current tag, CI, packaging, and release-checklist workflow
- Updated `CONTRIBUTING.md` with the development install command and current validation steps
- Exposed development dependencies through the `dev` package extra used by `pip install ".[dev]"`
- Lightly expanded the GitHub issue and pull-request templates with current checks and reporting guidance
- Aligned branch references in the contribution and release documentation with `master`

### 1.3.6 - 29.09.2026
- Fixed version and date of man page
- Fixed protected companion files being deleted when they are outside the selected file pattern
- Fixed `--no-lock-file` clearing the protection list for companion files
- Updated and corrected `DESIGN_DECISIONS.md` to match the current implementation

### 1.3.5 - 29.09.2026
- Corrected optional argument syntax for `--age-type`, `--list-only`, and `--verbose` in the man page
- Corrected `-v` and verbosity argument syntax in the README and man page
- Documented the required rule syntax for `--delete-companions` in the README
- Corrected CLI documentation for `--regex-mode` and optional `--folder-mode` syntax
- Corrected shell-quoting guidance and the regex example in the README and man page
- Corrected `--quarters` and `--weeks` option names in the README
- Added `--folder-mode` and `birthtime` value completion to Bash and Zsh completions
- Clarified the historical `--regex` to `--regex-mode` rename

### 1.3.4 - 04.06.2026
- Fixed test `test_month_quarter_year_retention`

### 1.3.3 - 22.02.2026
- Added common-linux self installer package

### 1.3.2 - 02.02.2026
- Fixed validation of incompatible arguments
- Added check: `--skip-by-size` to last-logic
- Changed output of verbose of deleting from "DELETE" to "Delete"

### 1.3.1 - 02.02.2026
- Added check: `--skip-by-size` must be combined with some retention option
- Optimized validation of arguments
- Add some tests

### 1.3.0 - 01.02.2026
- Added `--skip-by-filesize`
- Fixed bug: Logger._decisions was a class variable, but should be an instance variable
- Optimized help output

### 1.2.2 - 24.01.2026
- Added thk-systems debian repo
- Added consistent handling of symlinks (and add tests for that)

### 1.2.1 - 22.01.2026
- Fixed bug to delete folders

### 1.2.0 - 21.01.2026
- Fixed bug regarding `--max-age` (edge case)
- Added `--folder-mode` with tests
- Added `birthtime` as `--age-type` and added `--age-type` availability check
- More consistent use of terms like `keep`/`retain`, `prune`/`delete`
- Removed short options from shell completions
- Added (hidden) retention mode `--minutes`

### 1.1.2 - 14.01.2026
- Added tests for retention logic to avoid the bug of release 1.1.0
- Fixed: Default verbosity level is ERROR, if `--verbose` is not specified
- Clarified README.md

### 1.1.1 - 12.01.2026
- Fixed retention logic
- Optimized for relative paths

### 1.1.0 - 11.01.2026
- **BREAKING CHANGE:** If no files found by glob or regex a warning is printed instead of a raised error
- Added `--fail-on-delete-error`
- Added `--delete-companions`

### 1.0.4 - 05.01.2026
- Fixed bash and zsh completions

### 1.0.3 - 03.01.2026
- Removed generation of shell-completion und used manual created completion files

### 1.0.2 - 03.01.2026
- Fixed test to be more robust again its time of execution
- Optimized README.md for SEO
- Fixed and generalize error handling for validation (parser)
- Omit printing duplicate version on --version
- Cleanup and beautify --help output
- Added test for error handling for validation (parsing) and extend existing test for invalid arguments
- Revised DESIGN_DECISIONS.md and moved to root
- Added RELEASE_POLICY.md

### 1.0.1 - 02.01.2026
- Fixed error handling for max-age and max-size parsing (and validation overall)

### 1.0.0 - 02.01.2026 (initial production release)
- Added `--week13`
- Added templates for issues, pr's
- Activated dependabot
- Added hint regarding atomic operations
- Use ModernStrictArgParser  
  - avoid duplicated (like `-w 5` `--weeks 3`)  
  - suggest in case of argument typos (very simple)  
  - better error display  
  - better usage display  
- Add `--max-size / -s`  
- Add `--max-age / -i`  
- Add and implement `--regex-mode case / ignorecase` for `file_pattern`  
  - Rename `--regex` to `--regex-mode`  
- Add `--max-files / -f`  
- Add `--age-type`: `mtime` (default), `ctime`, `atime`  
- Refactor `main` method  
  - Use `ConfigNamespace` instead of `argparse.Namespace`  
- Use `age-type` (cached)  
- Add `--protect / -p` with glob or regex (same as selected for `file_pattern`)  
- Implement `protect`  
- Implement filter  
  - `max-size`  
  - `max-file`  
  - `max-age`  
- Implement locking  
- Fix max-age, relative to now  
- Implement message history per file  
  - Add skip message to that history (but after current message)  
  - Add everything else file-related to this history  
  - Rename to_(keep|prune) to keep|prune and keep_prune_decisions to log  
  - Use new method def insert_log(..., pos=0)  
  - verbose only first list element for INFO, anything else for debug "└── "  
- Cleanup code  
  - Remove redundancies  
  - Unify function signatures  
  - Use dataclass for retention results  
- Refactored code. - Used classes for  
  - FileStatsCache  
  - Logger  
  - Retention Logic  
- Fix Problem `-a 3 y`  
- Update README.md  
- Split lint and test workflows  
- Create shell-completions in build workflow  
- Update release workflow  
  - Add release artifacts to body  
  - Add changelog to body  
  - Add pure script  
- Review by ChatGPT (5.2, extended thinking)
- Create man page by ChatGPT (and edit manually later)  
- Add comprehensive test suite (coverage >= 80%)
- Add coverage badge

### 0.5.0-beta1 - 16.11.2025 (test release)
- Fixed bash shell completion path

### 0.5.0-beta0 - 16.11.2025 (test release)
- Pre-release (initial release)
