# Changelog

All notable changes to the Crosshairs addon are documented in this file.

## [1.7.1] - 2026-12-01

### Changed
- Supports World of Warcraft 12.1.7: the TOC Interface is now 120107 for retail, alongside 16001 for World of Warcraft: Forever.

## [1.7.0] - 2026-11-21

### Added
- Loads on World of Warcraft: Forever as well as retail: the TOC now lists Interface 16001. Forever has no global cooldown spell, so there the cursor circle fills for casts only ([#62](https://github.com/Tharavol/Crosshairs/issues/62)).

### Internal
- Removed fallbacks for APIs and templates the supported clients always have: the legacy `GetSpellCooldown`, `GetAddOnMetadata` and `InterfaceOptions_*` paths, and the template fallback chain with hand-built checkbox/slider visuals in the options panel ([#59](https://github.com/Tharavol/Crosshairs/issues/59))
- Trimmed comments that recounted past bugs, and dropped the `X-ReleaseNotes` TOC line, which README already covers ([#60](https://github.com/Tharavol/Crosshairs/issues/60))
- `scripts/validate-toc.lua` accepts a comma-separated Interface list. The daily TOC Interface check now tracks both the retail and WoW Forever versions, so its bump no longer rewrites the Interface line to retail only ([#63](https://github.com/Tharavol/Crosshairs/issues/63)).

## [1.6.1] - 2026-08-11

- Added an icon (`Ability_Hisek_Aim`) for the AddOns list and AddonCompartment button

## [1.6.0] - 2026-08-11

Adopts the cross-addon slash command standard (#57).

- Bare `/crosshairs` now opens the options panel instead of printing usage; `options`/`config`/`gui` no longer also dump the full command list after opening it
- Added `help`, `version` and `reset` (shared with the options panel's "Reset to Defaults" button, so the two can't drift apart)
- `debug` with no argument now toggles the current state and reports it, instead of falling through to usage; an unrecognised debug value is now rejected instead of silently ignored
- An unrecognised command now says which word wasn't understood before printing usage
- Only the command word is lowercased for matching; sub-tokens are lowercased individually where compared, not the whole input up front

## [1.5.2] - 2026-08-11

- Bump TOC Interface to 120100 for WoW 12.1.0
- Exclude CHANGELOG.md from the packaged zip
- Add X-ReleaseNotes with the addon summary and repository link

## [1.5.1] - 2026-08-07

Bugfix release.

- Fixed the options panel silently truncating after the "Cross" checkboxes on clients
  where no known slider/checkbox template resolves — Blizzard periodically renames or
  removes legacy UI templates, and the fallback path itself was unguarded, so a client
  missing both the modern and older template raised an uncaught error partway through
  building the panel (#53). Every template candidate is now tried safely, and both widget
  types fall back to minimal hand-drawn visuals rather than losing the rest of the panel
  when nothing resolves.

## [1.5.0] - 2026-08-06

Polish. No known bugs and no queued features going in -- a rough-edge sweep over
what v1.4.0 shipped rather than new scope.

- Fixed the options panel's widget stack (headings, checkboxes, sliders, colour swatches,
  the reset button) being able to run taller than the Blizzard AddOns settings canvas and
  silently clip. It now lives in a scroll frame, sized from the panel's actual rendered
  geometry rather than a guessed height, so it can no longer be cut off regardless of
  resolution or UI scale.
- Fixed `/crosshairs set <cross|circle> <in|out> <value>` accepting any trailing value at
  all: only `on`/`off`/`true`/`false` were ever meant to work, but a typo like `onn` fell
  through to `false` and still printed "Setting applied.", silently disabling the setting
  instead of reporting the bad input the way every numeric setter already does. Also
  documented the `true|false` alias in the command's usage text, since it was accepted but
  never advertised.

## [1.4.0] - 2026-08-06

Appearance and docs. The one group of changes since 1.2.4 that changes what existing
users actually see.

- Fixed the "Base radius" slider drawing 0.7x the value it displayed — a hidden scale factor meant a slider labelled "40" actually drew a 28px circle. Folded the factor into the default and deleted it; the slider now means what it says. Anyone with a saved non-default radius sees a one-time increase to match (accepted rather than migrated — not worth a SavedVariables version bump for a cosmetic value).
- Added colour swatches to the options panel for cross and circle colour (`ColorPickerFrame`-backed, stored as `{r,g,b,a}`), and raised the cross to the circle's strata (`MEDIUM`) so ordinary UI — action bars, a centred nameplate — can no longer occlude it entirely. Dark red over a dark dungeon floor was close to invisible before this.
- Fixed the options panel's widgets drifting up to 40px right down the page — each slider anchored 8px right of whatever it followed, and the offset compounded through the chain. Indentation is now measured from the panel's content column instead of the previous widget.
- Modernised the options panel's checkbox and slider templates (`UICheckButtonTemplate`, `UISliderTemplateWithLabels`), verified against several currently-maintained addons' actual field usage rather than guessed. Falls back to the previous templates if a modern one fails to resolve on a given client, so a bad guess degrades instead of breaking the panel.
- Trimmed the README's Notes section (a duplicate, less-complete copy of this changelog) down to a link here.

## [1.3.0] - 2026-08-06

Structural work. No intended change in user-facing behaviour, except the circle's
per-tick rendering path (#10), which changes how the circle is drawn but not what it
looks like.

- Fixed slash dispatch reporting `unknown setting: segments` for `/ch set segments <n>` followed by a trailing word (e.g. `/ch set segments 200 please`) — the generic 4-argument visibility-toggle branch was checked before the numeric setters and swallowed them. Dispatch is now table-driven: each numeric setting is one entry (DB key, label, apply callback), matched before visibility toggles regardless of trailing words.
- Cut the circle's per-tick WoW API calls from roughly 20,000/sec at the default 200 segments to a handful. Segment geometry (`SetPoint`) is now cached and only recomputed when radius or segment count actually changes; colour is set once at build time and only alpha (`SetAlpha`) varies per tick. Cursor tracking now runs every frame instead of sharing the segment-appearance throttle, so the circle no longer visibly trails the cursor.
- Added `ns.Print`, giving every chat output site — previously each retyping `Crosshairs: `, and `status` with no prefix at all — one consistent, coloured, greppable prefix.
- Added a stub-API test harness (`tests/`), run in CI, that loads the addon against a stubbed WoW API and checks version-string formatting, `ADDON_LOADED` defaults, combat-visibility combinations, clamped hostile input, and the segment re-anchoring behaviour above.
- Removed load-time `pcall` calls in `Cross.lua`/`Circle.lua` that claimed to apply saved settings before `PLAYER_LOGIN` but, since SavedVariables aren't populated until `ADDON_LOADED`, only ever applied defaults. Defaults are now filled in exactly once, at `ADDON_LOADED`.

## [1.2.4] - 2026-08-06

Correctness fixes. No restructuring and no intended change to how anything looks.

- Fixed the cursor circle never tracking the global cooldown. `GetGCDFraction` used the pre-11.0 `GetSpellCooldown` signature, but modern retail returns a single info table, so the function returned `nil` on every call — silently, with no Lua error. The circle brightened only during an actual cast. It now branches on `C_Spell.GetSpellCooldown` and falls back to the old tuple form.
- Fixed debug mode being lost on `/reload`. The debug dot's `OnUpdate` polled the setting to show or hide itself, but WoW doesn't run `OnUpdate` on hidden frames, so it could never un-hide itself; it only ever appeared because the toggles called `Show()` directly. The script is now attached and cleared on toggle, and the saved state is applied at `PLAYER_LOGIN`.
- Fixed slash setters accepting unbounded values. `/ch set segments 100000` created 100,000 textures and hung the client, and because the value was saved it hung again on the next login. Ranges now live in one table in `Core.lua` that both the sliders and the slash setters read; the setters clamp, round to whole numbers, and report when they adjust a value. Settings already saved out of range are pulled back in on load, so an affected profile repairs itself.
- Fixed the login message reading `Crosshairs vv1.2.3 loaded` — release tags already carry a leading `v`, and both display sites prepended a second one. Running from an unbuilt git clone, where the packager's version keyword is left as-is rather than substituted, now reports as `dev` instead of the raw placeholder.
- Fixed `## Title` displaying as lowercase `crosshairs` in the in-game AddOns list, and reworded `## Notes`, which described only the crosshair and not the cursor circle.
- Fixed the README documenting the lowercase `AddOns\crosshairs` install path — the exact mismatch v1.2.3 existed to correct.
- Removed `CF_API_KEY` from the release workflow. It required an `## X-Curse-Project-ID` that was never added, so the path it documented could not work.
- Added a CI check that validates the TOC: every listed file exists with matching case, `## Interface` is a well-formed 5- or 6-digit number, `## Version` is present, and the TOC basename matches `package-as` in `.pkgmeta`.

## [1.2.3] - 2026-08-03

Packaging and tooling only — no functional changes.

- Renamed `crosshairs.toc` to `Crosshairs.toc` so it matches the addon folder name. WoW resolves this case-insensitively on Windows and macOS, but the packager and case-sensitive filesystems do not, so the mismatch was a latent packaging failure.
- Releases are now built by [BigWigsMods/packager](https://github.com/BigWigsMods/packager), so the zip contains only what the addon needs — `.github/`, `.luacheckrc` and `.pkgmeta` no longer ship.
- The version in the TOC now comes from the release tag instead of being maintained by hand, so it can no longer disagree with the release it was published under. Versions now carry a leading `v`.
- Added a GitHub Actions workflow running luacheck on every push and pull request.

## [1.2.2] - 2026-07-26
- Split the addon into `Core.lua`, `Cross.lua`, `Circle.lua`, `Options.lua`, and `Slash.lua` (previously one 700+ line file), sharing state through an addon-namespace table instead of file-scope locals.
- Removed the dev-only `/crosshairs test`, `diag`, and `circletest` commands and their scaffolding (test frames, forced-visibility hacks) — they were left over from building the circle renderer and had no use for end users.
- Removed per-tick debug spam (cursor position and quadrant-sample prints firing ~33 times/second) that made debug mode unusable; debug mode now logs only on actual setting changes.
- Fixed the circle segment size being computed by two different, disagreeing formulas in `BuildCircleLines` and `updateCirclePositions`; both now share one `GetSegmentSize` helper.
- Lowered the "Segments" slider max from 720 to 256 and the default from 512 to 200 — each segment is its own texture redrawn every ~30ms, so the old max risked real frame cost for little visible smoothness gain.
- Named the magic spell ID used for GCD tracking (`GCD_SPELL_ID = 61304`) with an explanatory comment.
- Added SPDX license headers to all source files.

## [1.2.1] - 2026-07-26
- Licensed under GPLv3 (see LICENSE).
- The addon now prints its version at login and shows it in the top-right corner of the options panel.

## [1.2.0] - 2026-07-20
**Feature summary:** a full graphical options panel, reachable the same way as other addons (e.g. AutoMailer), so settings no longer require slash commands.
- Added an options panel under Game Menu (Esc) > Options > AddOns > Crosshairs:
  - Checkboxes for cross/circle visibility in and out of combat, and debug mode.
  - Sliders for cross size/thickness and circle base radius/segment count/line thickness.
  - A "Reset to Defaults" button that restores every setting at once.
- `/crosshairs options` (and `/ch options`) now opens the panel directly, in addition to printing the slash command list.
- Fixed a bug where the options panel/category and the `circletest` toggle state were never properly declared as locals, so the panel could never actually register and the toggle leaked into globals.
- Removed dead code left over from an earlier preview feature (`UpdatePreview` calls that referenced a function which no longer existed).
- Added a `.luacheckrc` and cleaned up the addon so it lints clean with `luacheck`.

## [1.1.2]
- Updated TOC Interface to 12.0.7 (Interface: 120007).

## [1.1.1]
- Fixed addon load issue when the options panel is unavailable during Blizzard settings registration.
- Added safety checks around `InterfaceOptions_AddCategory` / `Settings.RegisterAddOnCategory` calls.
- Improved debug logging for settings registration failures.

## [1.1]
- Circle now brightens clockwise from the top based on cast or global cooldown progress.
- Increased brightness range for better visibility.
- Added `/crosshairs off` and `/crosshairs on` commands for global visibility control.
- Fixed errors related to API availability and texture handling.
- Updated TOC to 12.0.5.

## [1.0]
- Cross: two 100-pixel lines intersecting at screen center, 2 pixels thick, red.
- Circle: light blue, composed of small segments; base radius ~40px and expands while Alt is pressed.
- Settings are saved between sessions (SavedVariables: `CrosshairsDB`).
