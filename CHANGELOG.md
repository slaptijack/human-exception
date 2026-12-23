# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.2](https://github.com/slaptijack/human-exception/compare/v0.5.1...v0.5.2) - 2026-12-23

### Added

- *(console)* add n/p report navigation within Signal threads ([#239](https://github.com/slaptijack/human-exception/pull/239))
- *(console)* render single- and multi-report SIGNALS threads ([#238](https://github.com/slaptijack/human-exception/pull/238))
- *(console)* introduce stable Signal threads and a static three-report fixture ([#237](https://github.com/slaptijack/human-exception/pull/237))
- *(console)* split Signal confidence into source trust and claim confidence ([#231](https://github.com/slaptijack/human-exception/pull/231))

### Other

- *(deps)* bump the cargo-minor-and-patch group across 1 directory with 3 updates ([#242](https://github.com/slaptijack/human-exception/pull/242))
- *(deps)* bump release-plz/action from 0.5.133 to 0.5.148 in the actions-minor-and-patch group ([#240](https://github.com/slaptijack/human-exception/pull/240))

## [0.5.1](https://github.com/slaptijack/human-exception/compare/v0.5.0...v0.5.1) - 2026-11-13

### Added

- *(console)* session-only inspected marker for Signals entries ([#225](https://github.com/slaptijack/human-exception/pull/225))
- *(console)* scroll the Signals detail pane when focused ([#223](https://github.com/slaptijack/human-exception/pull/223))
- *(console)* scannable Signals list rows with subject, preview, and fixed row height ([#219](https://github.com/slaptijack/human-exception/pull/219))
- *(console)* Signals detail pane adds authored provenance, context, and opportunity status ([#217](https://github.com/slaptijack/human-exception/pull/217))

### Fixed

- *(console)* count a Signal as inspected once it is presented ([#229](https://github.com/slaptijack/human-exception/pull/229))
- *(console)* allow Enter to inspect an actionable Signal from the focused detail pane ([#228](https://github.com/slaptijack/human-exception/pull/228))

### Other

- *(console)* align Signals mockups with the shipped header, footer, and focus cue ([#220](https://github.com/slaptijack/human-exception/pull/220))

## [0.5.0](https://github.com/slaptijack/human-exception/compare/v0.4.3...v0.5.0) - 2026-11-13

### Added

- *(console)* add Gmail-style Signals shortcuts and ? keyboard help ([#210](https://github.com/slaptijack/human-exception/pull/210))
- *(console)* surface First Contact evidence in After Action ([#203](https://github.com/slaptijack/human-exception/pull/203))
- *(simulation)* close the reactive-controller budget gap for First Contact ([#201](https://github.com/slaptijack/human-exception/pull/201))
- *(simulation)* tune First Contact scan, hazard, and budget pressure ([#197](https://github.com/slaptijack/human-exception/pull/197))
- *(simulation)* add the authored First Contact configuration matrix ([#196](https://github.com/slaptijack/human-exception/pull/196))
- *(simulation)* [**breaking**] give First Contact an explicit per-run configuration seam ([#195](https://github.com/slaptijack/human-exception/pull/195))

### Fixed

- *(lua-controller)* replace deprecated fetch_update with try_update ([#212](https://github.com/slaptijack/human-exception/pull/212))

### Other

- *(deps)* bump release-plz/action from 0.5.131 to 0.5.133 in the actions-minor-and-patch group ([#205](https://github.com/slaptijack/human-exception/pull/205))
- *(deps)* bump the cargo-minor-and-patch group across 1 directory with 3 updates ([#208](https://github.com/slaptijack/human-exception/pull/208))
- *(first-contact)* prove adaptive behavior rewards end to end ([#204](https://github.com/slaptijack/human-exception/pull/204))
- *(readme)* reframe the fixed First Contact map as contributor-only reference ([#202](https://github.com/slaptijack/human-exception/pull/202))
- *(examples)* simplify the First Contact reference controller ([#198](https://github.com/slaptijack/human-exception/pull/198))
- *(first-contact)* define the configuration-model programming-strategy contract ([#194](https://github.com/slaptijack/human-exception/pull/194))

## [0.4.3](https://github.com/slaptijack/human-exception/compare/v0.4.2...v0.4.3) - 2026-09-03

### Added

- *(console)* withdraw the resolved First Contact signal from connected SIGNALS ([#181](https://github.com/slaptijack/human-exception/pull/181))
- *(console)* render Network Bootstrap as an in-place Console transition ([#180](https://github.com/slaptijack/human-exception/pull/180))
- *(console)* render the diegetic Network Bootstrap sequence ([#178](https://github.com/slaptijack/human-exception/pull/178))
- *(console)* route First Contact's connecting success into Network Bootstrap ([#177](https://github.com/slaptijack/human-exception/pull/177))
- *(console)* add the first-launch bootstrap introduction from slaptijack@ ([#175](https://github.com/slaptijack/human-exception/pull/175))
- *(console)* make the pre-First-Contact Console genuinely local ([#174](https://github.com/slaptijack/human-exception/pull/174))
- *(console)* persist operator-network connectivity ([#172](https://github.com/slaptijack/human-exception/pull/172))
- *(cli)* gate direct script execution behind --developer-mode ([#171](https://github.com/slaptijack/human-exception/pull/171))
- *(console)* complete conventional navigation for read-only scroll panes ([#158](https://github.com/slaptijack/human-exception/pull/158))
- *(console)* complete conventional navigation for Signals ([#157](https://github.com/slaptijack/human-exception/pull/157))

### Other

- *(console)* prove the isolated-to-operator lifecycle end to end ([#182](https://github.com/slaptijack/human-exception/pull/182))
- *(console)* reframe First Contact success as an operator-network connection ([#176](https://github.com/slaptijack/human-exception/pull/176))
- *(console)* define the bootstrap-to-network Console contract ([#170](https://github.com/slaptijack/human-exception/pull/170))
- *(console)* close cross-console navigation audit gaps for #151 ([#159](https://github.com/slaptijack/human-exception/pull/159))
- *(console)* introduce shared focus-aware navigation intents ([#156](https://github.com/slaptijack/human-exception/pull/156))
- *(console)* define the console-wide navigation contract ([#154](https://github.com/slaptijack/human-exception/pull/154))

## [0.4.2](https://github.com/slaptijack/human-exception/compare/v0.4.1...v0.4.2) - 2026-08-31

### Added

- *(console)* make the exact deployed source fully inspectable ([#152](https://github.com/slaptijack/human-exception/pull/152))
- *(console)* navigate the complete Review Run chronology ([#144](https://github.com/slaptijack/human-exception/pull/144))
- *(console)* render the selected Review Run point ([#143](https://github.com/slaptijack/human-exception/pull/143))
- *(console)* track Review Run selection independently of the recorded run ([#142](https://github.com/slaptijack/human-exception/pull/142))
- *(console)* project completed operations into review points ([#141](https://github.com/slaptijack/human-exception/pull/141))
- *(console)* persist the deployment's initial observed state ([#140](https://github.com/slaptijack/human-exception/pull/140))
- *(tui)* remove the obsolete narrow console layout ([#139](https://github.com/slaptijack/human-exception/pull/139))
- *(tui)* require a 120x40 resistance console ([#138](https://github.com/slaptijack/human-exception/pull/138))

### Other

- *(console)* prove Review Run across terminal and failure boundaries ([#153](https://github.com/slaptijack/human-exception/pull/153))
- *(tui)* qualify the wide-glyph cursor viewport guarantee ([#128](https://github.com/slaptijack/human-exception/pull/128))

## [0.4.1](https://github.com/slaptijack/human-exception/compare/v0.4.0...v0.4.1) - 2026-08-26

### Added

- *(controller)* route focused Controller commands into the editor ([#118](https://github.com/slaptijack/human-exception/pull/118))
- *(controller)* render Controller source through the editor widget ([#117](https://github.com/slaptijack/human-exception/pull/117))
- *(controller)* introduce the authoritative Controller document adapter ([#116](https://github.com/slaptijack/human-exception/pull/116))
- *(controller)* adopt ratatui-code-editor as the editor foundation ([#115](https://github.com/slaptijack/human-exception/pull/115))

### Fixed

- *(controller)* sanitize control characters before they reach ratatui ([#123](https://github.com/slaptijack/human-exception/pull/123))

### Other

- *(tui)* describe the editor contract as shipped, not pending ([#124](https://github.com/slaptijack/human-exception/pull/124))
- *(controller)* prove comfortable editing at supported terminal sizes ([#121](https://github.com/slaptijack/human-exception/pull/121))
- *(controller)* prove the editor swap preserves gameplay and provenance ([#120](https://github.com/slaptijack/human-exception/pull/120))
- *(controller)* close bracketed-paste acceptance-criteria gaps ([#119](https://github.com/slaptijack/human-exception/pull/119))
- prove and select ratatui-textarea as the editor foundation ([#114](https://github.com/slaptijack/human-exception/pull/114))
- define the integrated Controller editor contract ([#113](https://github.com/slaptijack/human-exception/pull/113))
- move LCOV reporting out of the blocking CI check ([#111](https://github.com/slaptijack/human-exception/pull/111))

## [0.4.0](https://github.com/slaptijack/human-exception/compare/v0.3.0...v0.4.0) - 2026-08-18

### Added

- render a non-color focus marker on the active pane's title ([#103](https://github.com/slaptijack/human-exception/pull/103))
- key scroll state and clamping by pane identity ([#102](https://github.com/slaptijack/human-exception/pull/102))
- route pane-local input through focused panes ([#101](https://github.com/slaptijack/human-exception/pull/101))
- make F8 move focus and drive responsive pane visibility ([#100](https://github.com/slaptijack/human-exception/pull/100))
- model semantic pane identity and per-view focus ([#99](https://github.com/slaptijack/human-exception/pull/99))

### Fixed

- [**breaking**] restrict console module to its console::run entry point ([#108](https://github.com/slaptijack/human-exception/pull/108))
- keep focus affordances inert on single-content console surfaces ([#105](https://github.com/slaptijack/human-exception/pull/105))

### Other

- codify interaction-state and public-API review guidance ([#110](https://github.com/slaptijack/human-exception/pull/110))
- define the console pane-focus interaction contract ([#98](https://github.com/slaptijack/human-exception/pull/98))

## [0.3.0](https://github.com/slaptijack/human-exception/compare/v0.2.0...v0.3.0) - 2026-08-17

### Added

- align CLI First Contact report with TUI outcome hierarchy ([#75](https://github.com/slaptijack/human-exception/pull/75))
- apply the outcome hierarchy to unsuccessful First Contact runs ([#74](https://github.com/slaptijack/human-exception/pull/74))
- give successful First Contact clear operation closure ([#73](https://github.com/slaptijack/human-exception/pull/73))
- represent terminal operation conclusions as structured console state ([#72](https://github.com/slaptijack/human-exception/pull/72))
- preserve multiline text pasted into the controller editor ([#64](https://github.com/slaptijack/human-exception/pull/64))
- show F4 recovery hint on failed-operation screen ([#62](https://github.com/slaptijack/human-exception/pull/62))

### Fixed

- add blank-line spacing to the successful After Action report ([#79](https://github.com/slaptijack/human-exception/pull/79))
- advertise Ctrl+V, not Ctrl+Enter, as the Validate shortcut ([#60](https://github.com/slaptijack/human-exception/pull/60))

### Other

- extract a view-keyed pane-scroll mechanism from Help ([#78](https://github.com/slaptijack/human-exception/pull/78))
- define the First Contact outcome and closure contract ([#71](https://github.com/slaptijack/human-exception/pull/71))
- codify small-issue, one-PR delivery guidance ([#55](https://github.com/slaptijack/human-exception/pull/55))

## [0.2.0](https://github.com/slaptijack/human-exception/compare/v0.1.1...v0.2.0) - 2026-08-12

### Added

- complete the edit-deploy-observe-retry gameplay loop ([#53](https://github.com/slaptijack/human-exception/pull/53))
- run and observe reconnaissance live inside the resistance console ([#52](https://github.com/slaptijack/human-exception/pull/52))
- add an in-console Lua editor for the operation controller ([#51](https://github.com/slaptijack/human-exception/pull/51))
- surface resistance signals and target intelligence ([#50](https://github.com/slaptijack/human-exception/pull/50))
- build the interactive resistance-console session shell ([#49](https://github.com/slaptijack/human-exception/pull/49))

### Other

- define resistance console TUI ([#48](https://github.com/slaptijack/human-exception/pull/48))
- fix the v0.1.1 changelog entry and document the gap that caused it ([#39](https://github.com/slaptijack/human-exception/pull/39))

## [0.1.1](https://github.com/slaptijack/human-exception/compare/v0.1.0...v0.1.1) - 2026-08-07

### Added

- deliver the complete reconnaissance operation ([#35](https://github.com/slaptijack/human-exception/pull/35))
- render the discovered facility as a satellite view ([#34](https://github.com/slaptijack/human-exception/pull/34))
- add deterministic hazards and an operational budget ([#33](https://github.com/slaptijack/human-exception/pull/33))
- expose local observations and scanning to Lua ([#32](https://github.com/slaptijack/human-exception/pull/32))
- model a deterministic reconnaissance facility map ([#31](https://github.com/slaptijack/human-exception/pull/31))

### Fixed

- never pass a literal "false" dry_run to release-plz/action ([#37](https://github.com/slaptijack/human-exception/pull/37))

### Other

- enforce Conventional Commits PR titles ([#30](https://github.com/slaptijack/human-exception/pull/30))
- Add code coverage reporting to CI ([#28](https://github.com/slaptijack/human-exception/pull/28))
- Add the first playable command-line operation ([#21](https://github.com/slaptijack/human-exception/pull/21))
- Add the Lua controller boundary for the training simulation ([#19](https://github.com/slaptijack/human-exception/pull/19))
- Add deterministic drone training simulation ([#18](https://github.com/slaptijack/human-exception/pull/18))
- Add an immersive command-line interface with clap ([#17](https://github.com/slaptijack/human-exception/pull/17))
- *(deps)* bump release-plz/action from 1a0c5beec2fe4e91727549b5d2d0715ed28684bb to 2eb1d8bcb770b4c48ccfaad919734b38b51958c9 ([#12](https://github.com/slaptijack/human-exception/pull/12))
- enforce locked dependency resolution ([#15](https://github.com/slaptijack/human-exception/pull/15))
- *(deps)* bump actions/checkout from 4 to 7 ([#13](https://github.com/slaptijack/human-exception/pull/13))
- enable Dependabot for Cargo and GitHub Actions ([#11](https://github.com/slaptijack/human-exception/pull/11))
