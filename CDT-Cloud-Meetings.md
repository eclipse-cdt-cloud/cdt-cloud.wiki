## Purpose

Connect with the people behind CDT Cloud in one of our virtual CDT Cloud community meetings.
In these meetings, we discuss the status of all CDT Cloud projects and initiatives, coordinate tasks, and exchange ideas.
These meetings are open to everyone interested in CDT Cloud! Feel free to join!

## Upcoming dates and connection details

We meet every month on the third Monday at 16:00 Central European Time.
You can also import the [open CDT Cloud meeting calendar](https://calendar.google.com/calendar/u/0?cid=Y184YzFkM2FmYWQ1MDEzZTNiZTNiNTg4ZTY0NGE5YWM3N2YyNGNhZTA4YmI0ZWI4NjM2NjNkYWQ2YTUyMjU1ZTU2QGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20) ([Web page](https://calendar.google.com/calendar/embed?src=c_8c1d3afad5013e3be3b588e644a9ac77f24cae08bb4eb863663dad6a52255e56%40group.calendar.google.com), [ICS format](https://calendar.google.com/calendar/ical/c_8c1d3afad5013e3be3b588e644a9ac77f24cae08bb4eb863663dad6a52255e56%40group.calendar.google.com/public/basic.ics)) to get the dates into your calendar.

The next meetings are:

  * Monday, Jan 25, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>
  * Monday, Feb 22, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>
  * Monday, Mar 22, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>
  * Monday, Apr 26, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>
  * Monday, May 24, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>
  * Monday, Jun 28, 2027 · 16:00 – 17:00 CET · <https://meet.google.com/fyw-gpev-ujs>

## Agenda

### Jan 25, 2027

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * (Ongoing) Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to talk to Thomas
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * (Ongoing) Jens to decide on next steps for improved collaboration and visibility of collaboration
    * [Debug Project board](https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3), [Milestones](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/milestones). One milestone per repo labeled "Next Release", rename to release version at release time to track changes going into a release. (Needs documentation somewhere)
    * `eclipse-cdt-cloud` [organization profile README](https://github.com/eclipse-cdt-cloud) added with [`.github #2`](https://github.com/eclipse-cdt-cloud/.github/pull/2).
  - Trace Compass Cloud
    - Jonah to work with Matthew to resolve publishing if not done already
    - Jonah/Matthew to send out updated Trace Compass monthly meeting invite
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * TheiaCon this week
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Try-Now version available: https://try.theia-cloud.io/
    * Pending: Update website: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Has publishing been resolved? Action: Jonah to follow up with Matthew to get the below merged improvements released
    * Trace Compass's monthly meeting is being rescheduled to first Wednesday of the month at 11am Ottawa / 4pm UK / 5pm EU time
      - Action: Jonah/Matthew to send updated invitation
    * Recent improvements to CSV and Chrome JSON export
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/423 
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/415
    * Upcoming changes
      * Loading XML analysis files - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/427
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) [Jens/Jonah]
    * cdt-gdb-adapter
      * v2.0.0 released: bug fixes and removal of DAP custom commands for memory window.
      * [#566](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/566) - Paused: Show global variables in Variables view
    * CDT GDB Adapter extension
      * v3.0.0 released: bug fixes, removal of Memory Window, removal of Amalgamator.
      * [#254](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/254) - In progress: Multi-core debugging: Stepping on one core jumps to the other core's paused location when the first core is slow to respond
        * Requires fixes in VS Code upstream. To follow up after if fixes are required in Theia.
    * From last time
      * Discussions of future work
        * Merge adapter/extension repos and upgrade to npm in the future.
        * This is a nice to have, but no one has it on their todo lists yet
      * Jens to look into how to test auxgdb in a way that doesn't require ARM tooling
      * Fix copyright header
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * No release
    * [#198](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/198) - Done: Do not use Buffer in the extension host code (fixes browser support).
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * No release
    * [#155](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pull/155) - Done: Fix partial refresh so large peripherals stay in sync
    * [#157](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pull/157) - Done: Give sibling I/O nodes unique ids so the tree can scroll past duplicates.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * No updates
  * Multi-project Clangd VS Code Extension updated: https://github.com/eclipse-cdt-cloud/vscode-clangd/pull/11
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Conferences relevant to project
  * [Theia Con](https://www.eclipse.org/events/2026/theiacon/) is this week
  * [OCX 2027](https://ocxconf.org/) call for papers and registration is now open
* AoB
* Confirm next meeting
  * Meeting in Dec?
  * Next year?
* New actions log

### Nov 23, 2026 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * (Ongoing) Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to coordinate 
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * (Ongoing) Jens to decide on next steps for improved collaboration and visibility of collaboration
    * [Debug Project board](https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3), [Milestones](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/milestones). One milestone per repo labeled "Next Release", rename to release version at release time to track changes going into a release. (Needs documentation somewhere)
    * `eclipse-cdt-cloud` [organization profile README](https://github.com/eclipse-cdt-cloud) added with [`.github #2`](https://github.com/eclipse-cdt-cloud/.github/pull/2).
  * Jonah to turn on code rabbit for cdt-gdb-adapter (in progress, [EF helpdesk !7910](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/work_items/7910))
    * Code Rabbit is on now
    * May need some tuning to make this useful
    * Concern shared that between code rabbit and co-pilot reviews there may be too much chatter to make things useful
  - Trace Compass Cloud
    - Jonah to work with Matthew to resolve publishing if not done already
    - Jonah/Matthew to send out updated Trace Compass monthly meeting invite
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * TheiaCon this week
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Try-Now version available: https://try.theia-cloud.io/
    * Pending: Update website: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Has publishing been resolved? Action: Jonah to follow up with Matthew to get the below merged improvements released
    * Trace Compass's monthly meeting is being rescheduled to first Wednesday of the month at 11am Ottawa / 4pm UK / 5pm EU time
      - Action: Jonah/Matthew to send updated invitation
    * Recent improvements to CSV and Chrome JSON export
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/423 
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/415
    * Upcoming changes
      * Loading XML analysis files - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/427
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) [Jens/Jonah]
    * cdt-gdb-adapter
      * v2.0.0 released: bug fixes and removal of DAP custom commands for memory window.
      * [#566](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/566) - Paused: Show global variables in Variables view
    * CDT GDB Adapter extension
      * v3.0.0 released: bug fixes, removal of Memory Window, removal of Amalgamator.
      * [#254](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/254) - In progress: Multi-core debugging: Stepping on one core jumps to the other core's paused location when the first core is slow to respond
        * Requires fixes in VS Code upstream. To follow up after if fixes are required in Theia.
    * From last time
      * Discussions of future work
        * Merge adapter/extension repos and upgrade to npm in the future.
        * This is a nice to have, but no one has it on their todo lists yet
      * Jens to look into how to test auxgdb in a way that doesn't require ARM tooling
      * Fix copyright header
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * No release
    * [#198](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/198) - Done: Do not use Buffer in the extension host code (fixes browser support).
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * No release
    * [#155](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pull/155) - Done: Fix partial refresh so large peripherals stay in sync
    * [#157](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pull/157) - Done: Give sibling I/O nodes unique ids so the tree can scroll past duplicates.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * No updates
  * Multi-project Clangd VS Code Extension updated: https://github.com/eclipse-cdt-cloud/vscode-clangd/pull/11
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Conferences relevant to project
  * [Theia Con](https://www.eclipse.org/events/2026/theiacon/) happened
  * [OCX 2027](https://ocxconf.org/) call for papers and registration is now open
* AoB
 * We'll do a committer review
* Confirm next meeting
  * Jan 25, 2027
* New actions log
 * Philip: Talk to Thomas about CDT Cloud rename
 * Committer review

### Oct 26, 2026

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * (Ongoing) Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to coordinate 
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * (Ongoing) Jens to decide on next steps for improved collaboration and visibility of collaboration
    * [Debug Project board](https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3), [Milestones](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/milestones). One milestone per repo labeled "Next Release", rename to release version at release time to track changes going into a release. (Needs documentation somewhere)
    * `eclipse-cdt-cloud` GH Landing Page Draft: TODO PR incoming
  * Jonah to turn on code rabbit for cdt-gdb-adapter (in progress, [EF helpdesk !7910](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/work_items/7910))
    * Code Rabbit is on now
    * May need some tuning to make this useful
    * Concern shared that between code rabbit and co-pilot reviews there may be too much chatter to make things useful
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * TheiaCon this week
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Planned for Q3, much of the work completed already: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Has publishing been resolved? Action: Jonah to follow up with Matthew to get the below merged improvements released
    * Trace Compass's monthly meeting is being rescheduled to first Wednesday of the month at 11am Ottawa / 4pm UK / 5pm EU time
      - Action: Jonah/Matthew to send updated invitation
    * Recent improvements to CSV and Chrome JSON export
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/423 
      - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/415
    * Upcoming changes
      * Loading XML analysis files - https://github.com/eclipse-cdt-cloud/vscode-trace-extension/pull/427
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) [Jens/Jonah]
    * [In Progress] - [cdt-gdb-adapter #253](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/pull/253): Removes amalgamator from extension
      * About to be merged and a new release of adapter/vscode will be made
      * The memory view is now fully removed from the extension in favour of [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) 
    * Discussions of future work
      * Merge adapter/extension repos and upgrade to npm in the future.
      * This is a nice to have, but no one has it on their todo lists yet
    * [In Progress] - [cdt-gdb-adapter #566](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/566): Show global variables in Variables view
      * This is returning to draft to better understand the problem.
    * frame/thread ready to merge
    * Jens to look into how to test auxgdb in a way that doesn't require ARM tooling
    * Fix copyright header
    * [In Progress] - [cdt-gdb-adapter #582](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/582): Add missing --frame --thread MI args
      * This is now well reviewed and is about to be merged
      * Some review comments need addressing about copyright headers
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * No updates
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * Two releases have been made, [1.10.0](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/releases/tag/v1.10.0) and [1.11.0](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/releases/tag/v1.11.0). See the release pages for further details.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * No updates
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Conferences relevant to project
  * [Theia Con](https://www.eclipse.org/events/2026/theiacon/) is this week
  * [OCX 2027](https://ocxconf.org/) call for papers and registration is now open
* AoB
* Confirm next meeting
  * Nov 23
* New actions log
  - Trace Compass Cloud
    - Jonah to work with Matthew to resolve publishing if not done already
    - Jonah/Matthew to send out updated Trace Compass monthly meeting invite

### Sep 28, 2026
* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to coordinate 
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * Jens to decide on next steps for improved collaboration and visibility of collaboration
    * [Debug Project board](https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3), [Milestones](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/milestones). One milestone per repo labeled "Next Release", rename to release version at release time to track changes going into a release. (Needs documentation somewhere)
    * `eclipse-cdt-cloud` GH Landing Page Draft: TODO - attach the files.
  * Jonah to turn on code rabbit for cdt-gdb-adapter (in progress, [EF helpdesk !7910](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/work_items/7910))
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * TheiaCon Talk Proposals?
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Planned for Q3: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Important topic: publishing from cdt cloud is tied to theia tokens. I [Matthew] am not a theia admin... so I cannot release my code. how can we continue without breaking things for people?
    - Trace compass updates.
      - Perf - New perf.data trace type parsing Linux perf files + flame chart / flame graph analyses.
      - Add OTLP Support - OpenTelemetry (OTLP) trace support. Largest effort by far.
      - Cursor- Adds an AI-agent trace format.
      - Sqlite- New SQLite trace type with a self-contained zero-dependency SQLite-3 reader.
      - Java flight recorder and thread dump
      - xy: Add mipmap-based downsampling for XY data providers
      - CTF cleanup
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jens/Jonah]
    * [cdt-gdb-adapter #565](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/565): Invalidate variables after writing memory
    * [In Progress] - [cdt-gdb-adapter #566](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/566): Show global variables in Variables view
    * [In Progress] - [cdt-gdb-adapter #253](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/pull/253): Removes amalgamator from extension
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * [Memory Inspector 1.3.0](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/releases/tag/v1.3.0) Release
      * Opt-in data breakpoint support, open from Watch window, hex file load support for addresses with MSB set, broken cell updates/rendering, dependency updates.
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * No updates
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * No updates
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Confrences relevant to project
* AoB
* Confirm next meeting
  * Oct 26
* New actions log


### August 24, 2026
* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to coordinate 
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * Jens to decide on next steps for improved collaboration and visibility of collaboration
    * More experimentation
      * [Project board](https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3) (for now committer only), [Milestones](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/milestones). Have one milestone per repo labeled "Next Release" and rename to release version at release time. Would help with reporting/awareness of what went/goes in when if maintained.
      * Any concerns with test-driving this further in the open? Probably needs some documentation.
    * Agree with statement from someone else: Real problem is to find information on the project at landing page. Especially "how to get involved" or "monthly meetings" on the front-page. Next step to draft something there.
  * Jonah to turn on code rabbit for cdt-gdb-adapter
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * Major release of a component should be promoted - component leads should advise Philip
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Planned for Q3: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew] Cannot make it, arm feature idea is implemented, stuck since we cannot publish to npm. opened a bug with ef. 
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jens/Jonah]
    * [Christian]: Discussion welcome in [#567 How to support GDB’s symbol index cache?](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/567)
    * [Omar/Jens]: Stalled discussion [#540 Default display values of Core Registers](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/540)
    * CDT GDB Adapter Extension [v2.9.1](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/releases/tag/v2.9.1) released, defect fixes in new features (active source line highlight)
    * Pending PRs - need to follow up
      * [#565 - Invalidate variables after writing memory](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/565)
      * [#566 - Show global variables in Variables view](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/566)
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * Some progress by Omar and myself to prepare a release (dependency updates).
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * [#130 - Add API to re-initialize peripheral view with deferred SVD path](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pull/130)
    * Not yet released.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * No update
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Confrences relevant to project
* AoB
* Confirm next meeting
  * Sep 28
* New actions log


### July 27, 2026 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Action: Philip to coordinate 
    * Considered maybe Eclipse Embedded Tools or align with cloud devtools
    * Cloud DevTools WG is renaming into *Tool Builders Foundation*
    * *Embedded Tool Builders Foundation*?
  * Jens to decide on next steps for improved collaboration and visibility of collaboration
    * No significant progress since June meeting, still committed to drive forward.
    * Exploration of a board is https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3 (for now committer only)
  * Jonah to turn on code rabbit for cdt-gdb-adapter
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * Major release of a component should be promoted - component leads should advise Philip
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Planned for Q3: https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jens/Jonah]
    * [Jens]
        * CDT GDB Adapter Extension [v2.9.0](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/releases/tag/v2.9.0) released, incl. CDT GDB Adapter [1.10.0 ](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/releases/tag/v1.10.0)
            * Adds `run` setting to configure if stopped threads are set running or kept stopped on attach.
            * Auto-completion for GDB commands (`>` prefix) in repl view (e.g. Debug Console). Symbol names, etc to come later.
            * Improvements and fixes to active source line highlighting. Thanks to Paul and team for sharing their thoughts!
            * See full release notes [here](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/blob/main/CHANGELOG.md#290)
        * Known issues in 2.9.0 to be addressed soon: active source highlighting [disabled at e/o debug session](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/243), [writes to settings.json for unrelated debug sessions](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/244)
        * PR [#548](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/548) was reviewed.
    * Jonah to mark Amalgamator as archived, all discussions are complete
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * [Jens]
        * In Review: Fix for hex file loading with address > 0x80000000, see [PR #175](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/175)
        * Started with dependency updates for a new release (not pushed yet, progressing slowly).
    * Action: Paul to create ticket for variables overlay behaviour
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * [Jens]
        * Peripheral Inspector [v1.9.2](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/releases/tag/v1.9.2) released
            * [v1.9.1](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/releases/tag/v1.9.1) not published to OpenVSX/VS Code Marketplace due to CI issues.
            * Extension API package available [here](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/pkgs/npm/vscode-peripheral-inspector). Is 0.0.0 due to a bug in publishing process. Should be fixed to carry the real version with next release.
            * See changelog for [1.9.1](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/blob/main/CHANGELOG.md#v191---2026-06-24) and [1.9.2](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/blob/main/CHANGELOG.md#v192---2026-06-24) for changes published first with 1.9.2 to OpenVSX/VS Code Marketplace.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * [Jens]: No update
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Confrences relevant to project
* AoB
* Confirm next meeting
  * 24 August
* New actions log

### June 22, 2026 (Jonah)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too)
    * Considered just CDT, or maybe Eclipse Embedded Tools or align with cloud devtools
    * Action: Philip to coordiante 
  * Jens to decide on next steps for improved collaboration and visibility of collaboration
    * Spent some time looking at how project boards could work in GitHub tooling
    * Exploration of a board is https://github.com/orgs/eclipse-cdt-cloud/projects/2/views/3 (for now committer only)
  * Jonah to turn on code rabbit for cdt-gdb-adapter
* News
  * News is split across component updates
* Marketing [Philip/Jonas]
  * Some marketing to be done if/when project is renamed
  * Major release of a component should be promoted - component leads should advise Philip
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * CDT Cloud Blueprint being migrated to Theia
    * This will be promoted too
    * Planned at the end of summer break (TBC)
    * https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/107
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Arnaud is helping with reviews (specifically timeline chart PR) and will help in future with MCP
    * Need help with commits. (Only one committer - Arnaud will be one soon, when paperwork is done)
    * MCP Apps for Theia-IDE https://github.com/eclipse-theia/theia/pull/17489 (now merged)
    * MCP Hooks for Theia-IDE
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jens/Jonah]
    * [Jens]
      * CDT GDB Adapter Extension v2.8.0, incl. CDT GDB Adapter 1.9.0
        * Handle memory notifications, set expression values (watch values), breakpoint locations request for marking active source lines, bug fixes. (Thanks Omar, Asim, Christian!)
      * Changes since
        * Done: Refactor for downstream variants, fix for anonymous unions/structs, attach memory reference to evaluate responses (Thanks Christian and Omar!)
        * In Progress: Keep threads stopped on attach, de-duplicate error messages in debug console, defect fix/extension setting/source context menu entry for marking active source lines (Thanks Christian and Omar!)
      * Plan: release after in-progress ones complete (around the end of the month or early July)
    * [PR #548](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/548) needs review
    * Jonah to mark Amalgamator as archived, all discussions are complete
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * [Jens]
      * Done: "Show in Memory Inspector" in Watch context (Thanks, xoriath!), React dependency update (Thanks Stavros!)
      * In Review: Fix for hex file loading with address > 0x80000000 (Thanks, Stavros!)
      * [Feature Parity with Theia Extension](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/issues/5) (were talking about this a while ago)
    * Action: Paul to create ticket for variables overlay behaviour
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * [Jens]
      * In Progress: Fix around display when loading data and publishing API package to GitHub NPM registry (Thanks Omar!)
      * Plan: release after in-progress ones complete, among others to test including the published package
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * [Jens]: No update
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
    * Some of the changes already merged
    * More changes planned still in the future - https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/536#issuecomment-4519155650
  * Web debugging with cdt-gdb-adapter [Paul]
    * No actions planned
    * Renesas are using web debugging in release products now
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* Confrences relevant to project
* AoB
* Confirm next meeting
  * 27 Jul
* New actions log

### May 18, 2026 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * blueprint vs IDE naming vs Merging CDT Cloud Blueprint into Theia IDE --> Merge into Theia IDE
  * Ideas for a new name of CDT Cloud (given that Eclipse Cloud DevTools is renaming too) --> pushed to next meeting
  * Jens to decide on next steps for improved collaboration and visibility of collaboration --> pushed to next meeting
  * Jonah to turn on code rabbit for cdt-gdb-adapter --> pushed to next meeting
* News
  * [Jens] Blog from Arm about [Eclipse CDT Cloud collaboration](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/building-better-embedded-debugging-together)
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
     * Need help with commits. (Only one committer)
     * MCP Apps for Theia-IDE https://github.com/eclipse-theia/theia/pull/17489
     * MCP Hooks for Theia-IDE
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah/Jens]
    * [Jens]
      * CDT GDB Adapter 1.8.1 release with bug fixes mentioned already last month (Thanks to Asim!)
        * No extension release since 1.7.0!
      * Couple of changes in the pipe: memory change notifications, edit watch expression values, breakpoint handler race conditions, highlight possible breakpoint locations
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * [Jens]
      * Pending contribution - [show memory inspector in watch view context](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/166), couldn't make it work yet and then vacation.
      * New issues to triage.
    * [Philip] Will ask the team to compare and decide on what to keep in Theia IDE -- Theia Memory Extension or VS Code Memory Inspector
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * [Jens]: One new issue regarding `definitionPath` usage, need to reply
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Paul]
  * Web debugging with cdt-gdb-adapter [Paul]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
* AoB
* Confirm next meeting
  * 22 June
* New actions log

### Apr 27, 2026 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * blueprint vs IDE naming (see above) - to be discussed further at next meeting
    * Philip suggested to merge CDT Cloud Blueprint into Theia IDE (one more polished and popular experience that ALSO includes CDT related extensions)
    * Philip to send out email with this suggestion to the mailing list to trigger discussion
    * Final decision next meeting
  * Jonah to discuss with Florent use cases of Amalgamator and alternatives -> Done, Amalgamator will be archived
  * Jens to decide on next steps for improved collaboration and visibility of collaboration -> carry forward
  * Jonah to turn on code rabbit for cdt-gdb-adapter -> carry forward
  * Paul to take ownership of "Web debugging with cdt-gdb-adapter" initiative
    * Done
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Theia Blueprint --> Theia IDE... Should CDT Cloud Blueprint do the same? [ACTION to discuss in the future?]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * See News above about MCP
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah/Jens]
    * [Jens]
      * 1.7.1 release (cdt-gdb-adapter), thanks to Asim for driving it this time! No extension release since then.
      * Various fixes (breakpoint paths, exceptions, terminate request support) from various contributors (Jonah, duyhihi91, datphan9798, Omar, Thorsten).
      * Final touches to hex vs dec formatting by Omar (one pending PR on extension repo). Thanks to Christian for in-depth reviews!
      * [Feat: Setting Hardware/Software Breakpoint Types via Editor](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/pull/211): Mostly ready. Someone needs to capture introduced known issues. Ideally who introduces them. 🙂 
      * [Using detach command for disconnection](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/pull/522): discussion showed again that we need to better document connect/disconnect strategy. And make sure we don't work based on differing interpretations.
      * Open issues that need more time/couple of meetings: TODO - Jens: Map this to a project board. 🙂
        * [Discussion: Extending cdt-gdb-vscode and cdt-gdb-adapter for adopters](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/209)
        * [Review behavior of closing connections](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/525)
        * [Move from yarn to npm?](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/501)
        * [Discussion: "pauseIfNeeded" and similar behavior for non-stop mode](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/441)
        * [Incorrect sequence of launch/attach and configurationDone responses](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/410)
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
    * [Jens]
      * Contribution in review: [Add Show in Memory Inspector entry to Watch view context menu](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/166)
      * Needs [dependency updates](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/issues/162) before next release.
      * Some issues piled up for triage... 😞 
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * [Jens]
      * 1.9.0 release with performance improvements.
      * Couple of defect fixes (side effects of caching by yenanhbc, SVD processing defects by Thorsten from Arm)
      * Some preparations for creating [NPM package for extension API](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector/issues/95) (thanks Asim!). Next on Jens' ToDo list.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
    * [Jens] No updates.
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * More alignment between interested parties/contributors (project board, sharing plans, etc). Would it lower barrier for new contributors? [Jens]
  * Hardware Breakpoints [Paul]
  * Web debugging with cdt-gdb-adapter [Paul]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/227169
* AoB
* Confirm next meeting
  * 18 May
* New actions log

### Mar 23, 2026 (Jonah)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
  * CMSIS Meeting at Embedded World: mentioned collaboration and usage of Eclipse CDT Cloud parts (GDB adapter, Memory Inspector, Peripheral Inspector). [Jens]
  * Made an MCP for Trace Compass - token cost reduced from billions to thousands by using deterministic MCP to handle the data part allowing LLM to handle language part  [Matthew]
    * PR needs a review https://github.com/eclipse-tmll/tmll/pull/15
  * Matthew can make connection between Tracecompass contributor that speaks Vietnamese with Renesas' Vietnamese team
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Theia Blueprint --> Theia IDE... Should CDT Cloud Blueprint do the same? [ACTION to discuss in the future?]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * See News above about MCP
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah/Jens]
    * Extending the adapter: discussion [#209](https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/issues/209) [Christian]
    * [Update from Jens]
      * Activity from Asim to complete HW/SW breakpoint types
      * Released v2.7.0 to push out a series of fixes. Thanks to all contributors!
        * Preconnect commands before attaching to inferior/target.
        * Settings to control `updateThreadInfo` behavior.
        * Switch to trusted publishing after token policy changes on NPM.
      * Commands to allow (global) configuration of display radix. Work ongoing.
      * More contributions in the pipe, some stalled due to lack of responses.
    * For the amalgamator Florent and Jonah are planning to talk by email about it.
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
    * View performance improvements (lazy loading). Thanks for the contribution!
    * Extension API extended to expose interrupt name tables.
    * Dependency updates (been a while since last release).
    * Preparing next release. Considering publish of separate NPM package for extension API.
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * More alignment between interested parties/contributors (project board, sharing plans, etc). Would it lower barrier for new contributors? [Jens]
    * Where to publish common work that is happening?
    * Thomas Froment may be helpful in helping create this.
    * Theia has some good resources in this area
    * Markdown for https://github.com/eclipse-cdt-cloud/ ?
    * Action Jens to push forward with this area in general
  * Monthly Call on Trace-related Topics [Matthew]
    * Next call is 8 April
  * Hardware Breakpoints [Paul]
    * Asim created a PR https://github.com/eclipse-cdt-cloud/cdt-gdb-vscode/pull/211
    * Coordination between AMD on hardware breakpoints. 
  * Web debugging with cdt-gdb-adapter [Paul]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/227169
* AoB
  * Action Jonah to add Code Rabbit to cdt-gdb-adapter
  * Paul/Rnesass looking at synchronization in multi-core debug launches with some draft/prototype code around
  * OCX
* Confirm next meeting
  * 27 April
* New actions log
  * blueprint vs IDE naming (see above) - to be discussed further at next meeting
  * Jonah to discuss with Florent use cases of Amalgamator and alternatives
  * Jens to decide on next steps for improved collaboration and visibility of collaboration (see above)
  * Jonah to turn on code rabbit for cdt-gdb-adapter
  * Paul to take ownership of "Web debugging with cdt-gdb-adapter" initiative
  
### Feb 23, 2026 (Jonah)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
  * ARM and EclipseSource are working on joint blogpost on usage of CDT Cloud
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Follows Theia community release
    * CDT Cloud blueprint comes one month after quarterly Theia
    * Soon switching from Theia trace compass extension to VSCode trace compass extension
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew]
    * Matthew needs help to make a Trace Compass release, includes support of CTF2
    * Other features include various significant speed improvements
    * TMLL investigating MCP server - recommendation to use/investigate using skills instead
    * 11th March is next trace compass call
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah/Jens]
    * No special updates on the adapter
    * As for the amalgamator Renesas still using it and Florent @ ST has investigating use of it and will reach out to Jonah if he can be of help
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
    * Nathan + Philip discussed use of the clangd fork and what its future is
    * In reference to PR https://github.com/clangd/vscode-clangd/pull/810
    * vscode clangd extension needs additional contributions
* New Initiatives & Ideas
  * Monthly Call on Trace-related Topics [Matthew]
    * 11th March is next trace compass call
  * Hardware Breakpoints [Paul]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/227169
* AoB
* Confirm next meeting
  * 23 March at 16:00 Europe time
* New actions log
  * Release cdt-gdb-adapter once Christian asks in a PR with a small bug fix
  * Philip to track down differing links for meeting in google meet (Now done - correct meeting is https://meet.google.com/fyw-gpev-ujs)

### Jan 26, 2026

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Monthly Call on Trace-related Topics [Bernd]
  * Hardware Breakpoints [Philip/Mark]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * [Arm Device Manager VS Code Extension](https://marketplace.visualstudio.com/items?itemName=Arm.device-manager) to CDT Cloud?
* Confirm next meeting
  * ???
* New actions log

### Nov 24, 2025 (Jonah)

_Minutes included in italics_

* Welcome [All]
  * New attendee introductions
  * New committer introductions - [Christian](https://projects.eclipse.org/projects/ecd.cdt-cloud/elections/election-christian-walther-eclipse-cdt-cloud)
* Action items from previous meetings [All]
* News
  * _Significant new investment in Open VSX coming, evidenced by [Amazon's investment](https://blogs.eclipse.org/post/mike-milinkovich/aws-invests-strengthening-open-source-infrastructure-eclipse-foundation) and open job reqs (such as [this one](https://eclipsefoundation.applytojob.com/apply/jCJb8w7r8c/Infrastructure-Engineer?source=Our%20Career%20Page%20Widget) and others)_
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
  * _Reach out to Amazon and other interested parties and make sure they know this group exists_
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
    * _Ericsson is taking a step back from TraceCompass open source contributions (a business decision)_
    * _TraceCompass current Committers/Project Leads are looking for people to help transition the project to to keep in running well_
    * _Many new features and improvements in recent weeks_
      * _Markers on callstacks_
      * _Pinning rows in the Theia extension_
      * _Density view to show latency, this is in Java TraceCompass front-end, API in place for Theia/VSCode front-end, but not visible in UI yet_
      * _New raw data provider_
      * _CTF parser has significant (10,000x) performance improvements in some corner cases_
      * _CTF2 integration currently broken as exact specification and what is written by LTTNG differ slightly. This is a new specification version for CTF_
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
    * _New release of adapter in recent days that addresses usability issue and improves assembly debugging_
    * _Better handling of connect to running targets for cases where targets should not be stopped_
    * _Better handling / control of which threads stop to ensure that the "wrong" thread is not unnecessarily paused. This is extra important in machine control cases where stopping the wrong thread on a running system is extra problematic. In addition to improvements in the adapter, improvements in GDB are needed and being done_
    * _Amalgamator is not seeing much interest, without some new PRs/Issues soon the repo will be archived (it can be "un-archived" if needed)_
    * _If/when amalagamtor goes away, the memory view in the adapter extension can be removed in favour of the memory inspector_
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Monthly Call on Trace-related Topics [Bernd]
    * _In light of the news above, this becomes even more important, see actions below_
  * Hardware Breakpoints [Philip/Mark]
  * Web debugging with cdt-gdb-adapter [Tobias]
    * _If someone in the community is actively interested, please reach out to Tobias to see if we can progress this area_
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
    * _This has stalled on VSCode side, to progress this forward probably needs Theia or one of the other non-VSCode IDEs to implement and then return to Microsoft to get protocols and UI updated as needed, using the implemented versions as examples_
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * [Arm Device Manager VS Code Extension](https://marketplace.visualstudio.com/items?itemName=Arm.device-manager) to CDT Cloud?
    * _Stavros may be interested in this area, keep it on the agenda for another meeting_
* Confirm next meeting
  * Dec 22, 2025
    * _Provisionally cancelled as most won't be around Christmas week, can Philip try to reschedule to earlier in Dec or in the new year_
* New actions log
  * Jens: Create issue in amalgamator if desired to keep amalgamator live.
  * Mark/Paul: Create a monthly call on trace related topics with the support of Jonah/Matthew
  * Philip: Ensure that Paul (from Renesas) is included in Meeting invite for the CDT Cloud monthly meeting
  * Philip: Schedule next meeting


### Oct 6, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Monthly Call on Trace-related Topics [Bernd]
  * Hardware Breakpoints [Philip/Mark]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Session-specific Breakpoint support](https://github.com/microsoft/vscode/issues/181794) in VS Code [Jens]
  * Custom Disassembly View? [Rob/Jens] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * [Arm Device Manager VS Code Extension](https://marketplace.visualstudio.com/items?itemName=Arm.device-manager) to CDT Cloud?
* Confirm next meeting
  * November 24, 2025
* New actions log

### August 25, 2025 (Jens)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * Thank you Jonah (from Matthew)
* Confirm next meeting
  * September 29
* New actions log

### July 28, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * Extensions to support C/C++ (Microsoft enforcing its license for their proprietary extensions)
* Confirm next meeting
  * August 25th
* New actions log

### Jun 16, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * Extensions to support C/C++ (Microsoft enforcing its license for their proprietary extensions)
* Confirm next meeting
  * July 28th
* New actions log

### May 5, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * Extensions to support C/C++ (Microsoft enforcing its license for their proprietary extensions)
  * Commit signing, should we do it? [Matthew] https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits (Suggestion from last meeting)
  * SBOM export best practices?
* Confirm next meeting
  * June 16th
* New actions log

### Mar 24, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
    * Considering deprecating Theia Extension in favor of clarifying VSCode Extension (Still works in theia)
    * Moving packages to vscode extension
    * Multi-root repo
    * Would like other opinions on way forward.
    * TMLL is progressing well, next steps would be roofline model. May be interesting for ST/ARM/other hardware friends.
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
  * AI, finally got to C/C++ testing [Matthew]
  * Commit signing, should we do it? [Matthew] https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits
* Confirm next meeting
  * Jun 16th
* New actions log

### Feb 24, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Contact Rob to get a summary of multi-core debug VS Code state [Jens]
  * Send out an email to initiate potential initiative on web debug [Philip]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
* Confirm next meeting
  * Mar 24th
* New actions log


### Jan 27, 2025 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
* Marketing [Philip/Jonas]
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
     * CDT GDB VSCode/Adapter have published a new major version that includes the refactoring for web based debugger flows
     * This highlighted that the extension (cdt-gdb-vscode) is quite dated in technology and has failed to publish recently. I (Jonah) am considering doing a whole-scale update, which will mean another major version bump to highlight that change.
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Web debugging with cdt-gdb-adapter [Tobias]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
* Confirm next meeting
  * Feb 24th
* New actions log

### Dec 16, 2024 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
  * Philip to add TheiaCon talk links: https://www.youtube.com/watch?v=WKv-MquilXk&list=PLy7t4z5SYNaQAGs0tr_ZSv3h2GKH2G50X
* Marketing [Philip/Jonas]
  * Should we have a CDT Cloud youtube channel? -> Playlist: https://www.youtube.com/watch?v=WKv-MquilXk&list=PL0TurGuIIQyL10zF2-EhcXQUotAmzInFq
  * Is CDT Cloud the right name for this group? (Theia CDT? Code CDT?) -> Wait for decision renaming Theia IDE and then reconsider
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
     * CDT GDB VSCode/Adapter have published a new major version that includes the refactoring for web based debugger flows
     * This highlighted that the extension (cdt-gdb-vscode) is quite dated in technology and has failed to publish recently. I (Jonah) am considering doing a whole-scale update, which will mean another major version bump to highlight that change.
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
* AoB
* Confirm next meeting
  * Jan 27th
* New actions log

### November 25, 2024 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
* News
  * Rob to add OCXConf talk links - https://www.youtube.com/@EclipseFdn/videos
  * Philip to add TheiaCon talk links
   * Republish talks from TheiaCon
* Marketing [Philip/Jonas]
  * Should we have a CDT Cloud youtube channel?
    * Add playlist, Theia Youtube Channel
  * Is CDT Cloud the right name for this group? (Theia CDT? Code CDT?)
    * Wait for decision renaming Theia IDE and then reconsider
  * Cross project activities of interest (permanent item)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * CDT Cloud Blueprint 1.52 released
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
    * User-defined gant charts and x/y charts with minimal code modifications
    * Backend for custom flame graphs
    * New repo: trace-viewer-examples (2 docker examples with Theia standalone and traces)
    * Presentation at https://www.dorsal.polymtl.ca/en/evenements/dec2024
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
     * GDB DAP: Refactoring for web deployment support
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
  * Proposed eclipse projects for AI workgroup. Looking for interested parties.
    * Incubation in trace compass project while we await AI WG
    * TCXA Trace Compass Extended Assistant.
    * TMLL Trace server Machine Learning Library.
    * TRAICE Tracking rt ai carbon emissions.
* AoB
* Confirm next meeting
  * Dec 16th
* New actions log

### October 28, 2024 (Rob)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Fix API exposure in [eclipse-cdt-cloud/vscode-clangd](https://github.com/eclipse-cdt-cloud/vscode-clangd/issues/7) [Philip]
* News
  * Rob to add OCXConf talk links - https://www.youtube.com/@EclipseFdn/videos
  * TheiaCon is coming up - https://www.eclipse.org/events/2024/theiacon/
* Marketing [Philip/Jonas]
  * Should we have a CDT Cloud youtube channel?
  * Is CDT Cloud the right name for this group? (Theia CDT? Code CDT?)
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
    * Customisable backend from the frontend
    * ML additions for trace compass protocol
    * Time graph filtering
    * Immediate usability - use the UI before data is completely loaded
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
    * Keen to keep the extension agnostic of underlying debugger
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
    * Renesas planning to add export functionality
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
    * Confirmed web version uses web serial
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
  * Proposed eclipse projects for AI workgroup. Looking for interested parties.
    * Incubation in trace compass project while we await AI WG
    * TCXA Trace Compass Extended Assistant.
    * TMLL Trace server Machine Learning Library.
    * TRAICE Tracking rt ai carbon emissions.
* AoB
  * Amalgamator knowledge in extensions? [Rob] https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/133
  * Chair
* Confirm next meeting
* New actions log

### September 23, 2024 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Fix API exposure in [eclipse-cdt-cloud/vscode-clangd](https://github.com/eclipse-cdt-cloud/vscode-clangd/issues/7) [Philip]
* News
  * Debug toolbar contribution point has been merged: https://github.com/microsoft/vscode/pull/212499
  * Requesting multiple debug views in VS Code: https://github.com/microsoft/vscode/issues/225483
  * Extend support for data breakpoints in VS Code API: https://github.com/microsoft/vscode/pull/226735
* Marketing [Philip/Jonas]
  * OCX?
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
    * Split: https://github.com/microsoft/vscode/issues/227169
  * Proposed eclipse projects for AI workgroup. Looking for interested parties.
    * TCXA Trace Compass Extended Assistant.
    * TMLL Trace server Machine Learning Library.
    * TRAICE Tracking rt ai carbon emissions.
* AoB
  * Amalgamator knowledge in extensions? [Rob]
* Confirm next meeting
* New actions log

### July 22, 2024 (Philip)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Fix API exposure in [eclipse-cdt-cloud/vscode-clangd](https://github.com/eclipse-cdt-cloud/vscode-clangd/issues/7) [Philip]
* News
  * AST exposure API in vscode-clangd has been merged: https://github.com/clangd/vscode-clangd/pull/575
* Marketing [Philip/Jonas]
  * Presentation at the OpenHW Group
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
    * Steady march towards customizable back-end to reduce code required to make bespoke backend. https://github.com/eclipse-cdt-cloud/theia-trace-extension/pull/1079
    * Bug requesting discussion: https://github.com/eclipse-cdt-cloud/theia-trace-extension/issues/1091
    * 2 Trace Compass AI projects being openned.
    * XaF will be deprecated, any users?
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* AoB
  * Amalgamator knowledge in extensions? [Rob]
* Confirm next meeting
* New actions log

### June 24, 2024 (Rob)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Present: Debug Context state & events to synchronise disparate views and adapter across a session [Rob]
  * Create VS Code request for an event on call-stack change (including state) [Jonah]
  * Fix API exposure in [eclipse-cdt-cloud/vscode-clangd](https://github.com/eclipse-cdt-cloud/vscode-clangd/issues/7) [Philip]
* News ?
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* AoB
  * Amalgamater knowledge in extensions? [Rob]
* Confirm next meeting
* New actions log

### May 27, 2024 (Rob)

* Welcome [All]
  * New attendee introductions
* Action items from previous meetings [All]
  * Create VS Code request for an event on call-stack change (including state) [Jonah]
  * Fix API exposure in [eclipse-cdt-cloud/vscode-clangd](https://github.com/eclipse-cdt-cloud/vscode-clangd/issues/7) [Philip]
* News
  * [VS Code Breakpoint Mode (February 2024)](https://code.visualstudio.com/updates/v1_87#_debug)
  * [VS Code debugFocus API (insiders)](https://github.com/microsoft/vscode/pull/212190)
  * [VS Code debug view proposals](https://github.com/microsoft/vscode/issues/200880)
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives & Ideas
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Debug Context state & events to synchronise disparate views and adapter across a session [Rob]
  * Custom Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* AoB
  * Amalgamater knowledge in extensions? [Rob]
* Confirm next meeting
* New actions log

### April 22, 2024 (Philip)

* Welcome [All]
* Action items from previous meeting [All]
  * Create VS Code request for an event on call-stack change (including state) [Jonah]
  * Add PR to [cdt-cloud](https://eclipse.dev/cdt-cloud) to advertise new components
    * ~~[VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]~~
    * ~~[VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]~~
    * ~~[VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]~~
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Jens]
  * Multicore Debug? [Philip]
  * Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* Feedback, Ideas, Discussions
  * [vscode-clangd](https://github.com/clangd/vscode-clangd) support for custom LSPs [Rob]
* AoB
* Confirm next meeting
* New actions log

### March 25, 2024 (Rob)

* Welcome [All]
* Action items from previous meeting [All]
  * Create VS Code request for an event on call-stack change (including state) [Jonah]
  * Add PR to [cdt-cloud](https://eclipse.dev/cdt-cloud) to advertise new components
    * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
    * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
    * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
    * Evaluate current support together with a proof-of-concept gdb-dap and Theia implementation? [Asim, Mark]
  * Registers View (compare/contrast with peripheral inspector) [Rob]
  * Multicore Debug? [Philip]
  * Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* Feedback, Ideas, Discussions
  * [vscode-clangd](https://github.com/clangd/vscode-clangd) support for custom LSPs [Rob]
* AoB
* Confirm next meeting
* New actions log

### February 26, 2024 (Philip)

* Welcome [All]
* Action items from previous meeting [All]
  * Add some real-world HW breakpoint use cases to [the VS Code issue](https://github.com/microsoft/debug-adapter-protocol/issues/445) [All]
    * Microsoft are requesting feedback on:
      * https://github.com/microsoft/debug-adapter-protocol/issues/454
      * https://github.com/microsoft/debug-adapter-protocol/issues/455
  * Create VS Code request for an event on call-stack change (including state) [Jonah]
  * Add PR to [cdt-cloud](https://eclipse.dev/cdt-cloud) to advertise new components
    * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
    * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
    * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* Marketing [Philip/Jonas]
* CDT Cloud Update [Philip]
  * eclipse-cdt-cloud namespace / publisher for open-vsx.org and VS Code Marketplace (see [helpdesk issue](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/4341))
    * Decision: VS Code Marketplace & Open-vsx.org: "eclipse-cdt", NPM: "eclipse-cdt-cloud"
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
    * Test / dog food CDT Cloud Blueprint and give feedback in [this epic](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/72) [All]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd] [NodeJS Dash wrapper](https://github.com/eclipse-dash/nodejs-wrapper)
    * Move to github (https://github.com/eclipse-tracecompass/) 
    * Working on vscode extension part forwarding... eventually vscode extension will overtake theia. but not today [patch](https://github.com/eclipse-cdt-cloud/theia-trace-extension/pull/1043)
    * Rebase on latest theia in progress (no patch yet)
    * VSCode Plug-in in Open-VSX!
    * Working on releases of the trace components to NPM [viewer](https://open-vsx.org/extension/eclipse-cdt/vscode-trace-extension) [server control](https://open-vsx.org/extension/eclipse-cdt/vscode-trace-server)
    * MAJOR callstack improvements coming soon. Call for help wrt new features if anyone is interested in getting them faster, e.g.:
      * Flame Graph
      * Selection Flame Graph
      * Weighted Tree
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens/Rob]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens/Rob]
  * NEW! [VS Code Serial Monitor](https://github.com/eclipse-cdt-cloud/vscode-serial-monitor) [Jens/Rob]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives
  * Common way to deliver binaries alongside Theia / VS Code extensions [Kostiantyn]
  * Hardware Breakpoints [Philip]
  * Registers View (compare/contrast with peripheral inspector) [Rob]
  * Multicore Debug? [Philip]
  * Disassembly View? [Rob] - https://github.com/microsoft/vscode/issues/200880
* Feedback, Ideas, Discussions
  * [vscode-clangd](https://github.com/clangd/vscode-clangd) support for custom LSPs [Rob]
  * [New contribution proposal - trace-event-logger](https://github.com/eclipse-cdt-cloud/cdt-cloud/discussions/37) [Matthew]
* AoB
* Confirm next meeting
* New actions log

### January 22, 2024 (Rob)

* Welcome [All]
* Action items from previous meeting [All]
  * Add some real-world HW breakpoint use cases to [the VS Code issue](https://github.com/microsoft/debug-adapter-protocol/issues/445) [All]
    * Microsoft are requesting feedback on:
      * https://github.com/microsoft/debug-adapter-protocol/issues/454
      * https://github.com/microsoft/debug-adapter-protocol/issues/455
  * Test / dog food CDT Cloud Blueprint and give feedback in [this epic](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/72) [All, Hardy]
  * Follow up on VS Code request for an event on call-stack change [Rob]
    * [Rob] I was unable to find this, does anyone know where it lives?
    * [Rob] On this topic, I raised a common debug contribution point request here: https://github.com/microsoft/vscode/issues/200880
  * Add initial set of issues and features to the [peripheral-inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) repos [Jens]
* Marketing [Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd] [Youtube video](https://www.youtube.com/watch?v=Yqgu_ysFtnw) [NodeJS Dash wrapper](https://github.com/eclipse-dash/nodejs-wrapper)
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
  * [VS Code Clangd Multi-project](https://github.com/eclipse-cdt-cloud/vscode-clangd) [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
  * Multicore Debug [Philip?]
  * Disassembly View [Rob] - https://github.com/microsoft/vscode/issues/200880
  * Registers View (compare/contrast with peripheral inspector) [Rob]
  * Open-source alternative for the [Serial Monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) [Philip/Rob]
* Feedback, Ideas, Discussions
  * [vscode-clangd](https://github.com/clangd/vscode-clangd) support for custom LSPs [Rob]
  * [New contribution proposal - trace-event-logger](https://github.com/eclipse-cdt-cloud/cdt-cloud/discussions/37) [Matthew]
* AoB
* Confirm next meeting
* New actions log

### December 18, 2023 (Philip)

* Welcome [All]
* Action items from previous meeting [All]
  * Add some real-world HW breakpoint use cases to [the VS Code issue](https://github.com/microsoft/debug-adapter-protocol/issues/445) [All]
  * Test / dog food CDT Cloud Blueprint and give feedback in [this epic](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/72) [All, Hardy]
  * Follow up on VS Code request for an event on call-stack change [Rob]
    * [Rob] I was unable to find this, does anyone know where it lives?
    * [Rob] On this topic, I raised a common debug contribution point request here: https://github.com/microsoft/vscode/issues/200880
  * Add initial set of issues and features to the peripheral-inspector and memory-inspector repos [Jens]
* Marketing [Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * [CDT Cloud Blueprint](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint) [Stefan]
  * [Trace Compass Cloud](https://github.com/eclipse-cdt-cloud/vscode-trace-extension) [Matthew/Bernd]
  * [CDT GDB DAP Adapter](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter) and [Amalgamator](https://github.com/eclipse-cdt-cloud/cdt-amalgamator) [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Jens]
  * [VS Code Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Jens]
  * VS Code Clangd Multi-project [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
  * Multicore Debug [Philip?]
  * Disassembly View [Rob]
    * [Rob] No update
  * Registers View [Rob]
    * [Rob] We are looking into potentially OSS'ing a generic extension
  * Open-source alternative for the [Serial Monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) [Philip/Rob]
    * [Rob] We are still looking into OSS'ing our monitor
* Feedback, Ideas, Discussions
  * Rust Support?
* AoB
* Confirm next meeting
* New actions log

### November 27, 2023 (Rob)

* Welcome [All]
* Action items from previous meeting [All]
  * Create epic for collecting issues blocking a potential 1.0 release [Philip - done: [Epic](https://github.com/eclipse-cdt-cloud/cdt-cloud-blueprint/issues/72)]
  * Test / dog food CDT Cloud Blueprint and give feedback in epic above [all, Hardy]
  * Reach out to Gradle if they are interested in joining [Matthew]
* Marketing [Jonas]
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * [VS Code Memory Inspector](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector) [Rob]
  * VS Code Clangd Multi-project [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
  * Multicore Debug [Philip?]
  * Disassembly View [Rob]
  * Registers View [Rob]
  * ~~SVD Viewer~~ [Peripheral Inspector](https://github.com/eclipse-cdt-cloud/vscode-peripheral-inspector) [Rob]
* Feedback, Ideas, Discussions
  * Open-source alternative for the [Serial Monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) [Philip]
* AoB
* Confirm next meeting
* New actions log

### October 23, 2023 (Philip)

* Welcome [All]
* Action items from previous meeting [All]
  * Move subsequent meetings 1 hour back [Philip - Done]
* Marketing [Jonas]
  * Promoting version 1.0 release! [Matthew]
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * VS Code Clangd Multi-project [Philip]
* New Initiatives
  * Hardware Breakpoints [Philip]
  * Multicore Debug [Philip?]
  * Disassembly View [Rob]
  * Registers View [Rob]
  * SVD Viewer [Rob]
* Feedback, Ideas, Discussions
* AoB
* Confirm next meeting
* New actions log
  * Create epic for collecting issues blocking a potential 1.0 release [Philip]
  * Test / doog food CDT Cloud Blueprint and give feedback in epic above [all, Hardy]
  * Reach out to Gradle if they are interested in joining [Matthew]

### September 18, 2023 (Rob)

* Welcome [all]
* Action items from previous meeting [all]
  * Demo trace compass VSC Code extension [Matthew]
  * Look at [new initiatives](https://docs.google.com/spreadsheets/d/1AB8HOhqYceSVJFVGGJELPpQFX8miGMCSywpM7rAyrDo/edit?usp=sharing) and log your interest [All]
  * Think about topics for CDT Cloud Day @ EclipseCon [All] https://forms.gle/6ok53yrDf1k75jtg8
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * VS Code Clangd Multi-project [Philip]
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * [New debug initiatives](https://docs.google.com/spreadsheets/d/1AB8HOhqYceSVJFVGGJELPpQFX8miGMCSywpM7rAyrDo/edit?usp=sharing) [Rob]
* AoB
* Confirm next meeting
* New actions log
  * Move subsequent meetings 1 hour back [Philip]

### August 21, 2023 (Philip)

* Welcome [all]
* Action items from previous meeting [all]
  * Demo trace compass VSC Code extension [Matthew]
  * Look at new initiatives above and log your interest [All]
  * Think about topics for CDT Cloud Day @ EclipseCon [All] https://forms.gle/6ok53yrDf1k75jtg8
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * Remote (WebSocket) Debug Adapter [Rob]
  * VS Code Clangd Multi-project [Philip]
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * [Interest in new debug initiatives](https://docs.google.com/spreadsheets/d/1AB8HOhqYceSVJFVGGJELPpQFX8miGMCSywpM7rAyrDo/edit?usp=sharing) [Rob]
  * Multi-core debugging: we've received first input on requirements, but feel free to send in yours directly to Philip
* AoB
* Confirm next meeting
* New actions log
  * Look at new initiatives above and log your interest [All] (pushed to next meeting)
  * Multi-core debugging [Philip]

### July 17, 2023

* Welcome [all]
* Action items from previous meeting [all]
  * Review clangd PR at https://github.com/clangd/vscode-clangd/issues/498
  * Gathering of requirements and use cases for multi-core debug [Philip]
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * Remote (WebSocket) Debug Adapter [Rob]
  * VS Code Clangd Multi-project [Philip]
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * [Interest in new debug initiatives](https://docs.google.com/spreadsheets/d/1AB8HOhqYceSVJFVGGJELPpQFX8miGMCSywpM7rAyrDo/edit?usp=sharing) [Rob]
  * Multi-core debugging: we've received first input on requirements, but feel free to send in yours directly to Philip
* AoB
  * SIG and CDT Cloud Project [Jonas]
* Confirm next meeting
* New actions log

### June 19, 2023

* Welcome [all]
* Action items from previous meeting [all]
  * Ask about clangd advantages and send to Jonas [Jonah]
  * Done: Initiate discussion about a project format [Jonah] (interested: Rob, Stefan, Philip) - [Mailing List Post](https://www.eclipse.org/lists/cdt-cloud-dev/msg00039.html)
  * Started: Initiate gathering of requirements and use cases for multi-core debug [Philip] (interested: Rob, Mark, Kostiantyn, Jonah)
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * Remote (WebSocket) Debug Adapter [Rob]
  * VS Code Clangd Multi-project [Philip]
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * Interest in [Live Collaboration in Theia](https://github.com/eclipse-theia/theia/issues/2842) [Rob]
* AoB
  * SIG and CDT Cloud Project [Jonas]
* Confirm next meeting
* New actions log

### May 15, 2023

* Welcome [all]
* Action items from previous meeting [all]
  * All committers should enable two-factor authentication on Github [all]
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
  * VS Code Memory Inspector [Rob]
  * Remote (WebSocket) Debug Adapter [Rob]
  * VS Code Clangd Multi-project [Philip]
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * Multi-core debugging [Jonah]
  * Interest in [Live Collaboration in Theia](https://github.com/eclipse-theia/theia/issues/2842) [Rob]
  * Common infrastructure for a project concept [Philip]
* AoB
* Confirm next meeting
* New actions log
  * Ask about clangd advantages and send to Jonas [Jonah]
  * Initiate gathering of requirements and use cases for multi-core debug [Philip] (interested: Rob, Mark, Kostiantyn, Jonah)
  * Initiate discussion about a project format [Jonah] (interested: Rob, Stefan, Philip)

### April 17, 2023

* Welcome [all]
* Introduction to new format and feedback [Rob]
* Action items from previous meeting [all]
  * Provide release of your component for the Theia Community Release [all]
  * Update CDT.cloud → CDT Cloud where applicable [all]
  * CDT Cloud website/readme update, logo, etc. [Philip]
  * Share link to EclipseCon talk around CDT.Cloud [Philip] => https://www.youtube.com/watch?v=zDDAu2LDxSs
  * Plan Memory Inspector work with CDT.Cloud project leads [Rob]
    * [Memory Inspector Issues](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/issues)
* CDT Cloud Update [Philip]
* Component Updates
  * CDT Cloud Blueprint [Stefan]
  * Trace Compass Cloud [Matthew/Bernd]
  * CDT GDB DAP Adapter and Amalgamator [Jonah]
    * There is a trickle of bug fixes being applied and the main new feature added was discussed at the last meeting IIRC - [Support configuration when in Server Mode #227](https://github.com/eclipse-cdt-cloud/cdt-gdb-adapter/issues/227)
    * cdt-gdb-adapter also contributed a new version for latest Theia/cdt-cloud blueprint in [Add cdt-gdb-adapter version for Theia 1.34 #397](https://github.com/eclipse-theia/theia-website/pull/397) - thanks Philip for putting that together.
  * VS Code Memory Inspector [Rob]
    * [Variables and Variable Decorations](https://github.com/eclipse-cdt-cloud/vscode-memory-inspector/pull/16) - @colin-grant-work
  * VS Code Clangd Multi-project [Philip]
    * https://open-vsx.org/extension/EclipseSource/vscode-clangd-multi-project
* Marketing [Jonas]
* Feedback, Ideas, Discussions
  * DEFERRED: Multi-core debugging [Jonah]
  * Remote (Websocket) Debug Adapter [Rob]
    * https://github.com/eclipse-cdt-cloud/vscode-websocket-adapter
  * Common infrastructure for a project concept [Philip]
* AoB
  * [VS Code day](https://learn.microsoft.com/en-us/events/learn-events/vs-code-day-2023/?WT.mc_id=devcloud-0000-cxa)
* Confirm next meeting
* New actions log
  * All committers should enable two-factor authentication on Github [all]
