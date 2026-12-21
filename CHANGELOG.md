# Changelog

## [0.13.3] - 2026-12-21

### Changed
- The GTA markers at the job points are removed (the points keep their 3D prompts). The marker settings are gone from the panel.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `client/modules/points.lua`
- `web/*`

## [0.13.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.13.1] - 2026-12-18

### Changed
- Requires bxnde-bridge 0.21.0 or newer.

### Fixed
- The job menu could be opened while dead or downed; dying now closes the job windows.
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `client/modules/menu.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`

## [0.13.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-jobscreator:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `jobs`, `delete`, `stats`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/nui.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.12.7] - 2026-12-18

### Added
- Item pictures from the inventory in every item picker of the editor and in the shop, armory, crafting, selling and processing windows. Long names stay on one line and end with "...".

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.
- Your personal theme stays when you switch between a panel and its settings.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`
- `server/modules/actions.lua`

## [0.12.6] - 2026-12-17

### Fixed
- Closing the settings opened from the job editor could leave the editor on the screen without a working mouse cursor (when the personal theme used another layout than the server).

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.12.5] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)

## [0.12.4] - 2026-12-16

### Changed
- Hungarian texts: the last English text is translated.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*`

## [0.12.3] - 2026-12-16

### Changed
- The job menu entry in the server's radial menu is now off by default. The job menu keeps its own key (`F6`) and command.

### Fixed
- Turning the radial entry off in the panel now also removes it from the radial menu.

### Files
- `CHANGELOG.md`
- `client/modules/menu.lua`
- `fxmanifest.lua`
- `shared/defaults.lua`

## [0.12.2] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.12.1] - 2026-12-14

### Fixed
- The settings panel tutorial no longer opens when it is turned off in bxnde-bridge.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.12.0] - 2026-12-14

### Added
- Step-by-step tutorial in the settings panel: pages, changing a setting, saving and appearance. Task steps only move on when you really did them. Restart it any time with the cap button in the toolbar.
- The tutorial follows the bxnde-bridge setting (every open, only until finished once, or never). Needs bxnde-bridge 0.15.0 for the setting; without it the tutorial shows on every open.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `web/*`

## [0.11.4] - 2026-12-12

### Fixed
- A placed NPC ended up about 1 m higher than where you put it. The preview while placing now stands exactly where the NPC will be.
- Aiming at an NPC or object that is already placed (for example the old one of the point you are moving) put the new position on top of it. The aim now goes through placed NPCs and objects.

### Files
- `client/modules/displays.lua`
- `client/modules/placement.lua`
- `fxmanifest.lua`

## [0.11.3] - 2026-12-12

### Fixed
- The loading spinner is now always in the middle of the content area, on every page and every layout.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.11.2] - 2026-12-12

### Changed
- bxnde colour picker in place of the browser's native one: saturation / brightness area, hue slider, old / new preview, HEX and RGB inputs, palette and last used colours; Escape closes only the picker. Used by the custom accent colour and the Discord webhook colour.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.11.1] - 2026-12-12

Requires bxnde-bridge >= 0.12.0.

### Changed
- 3D placement, boss menu point moving and door selection show the bxnde placement preview (card with the point's name and icon, ring on the ground, facing arrow) instead of GTA markers.

### Fixed
- Pressing E in the 3D placement often did nothing (the key was checked after waiting for the aim test), so the mode stayed open and E reached other resources. The aim test is now instant and E belongs to the placement while it runs; the same fix for door selection.

### Files
- `client/modules/nui.lua`
- `client/modules/placement.lua`
- `client/modules/points.lua`
- `fxmanifest.lua`
- `web/*`

## [0.11.0] - 2026-12-12

Requires bxnde-bridge >= 0.11.2.

### Added
- "Shown in the world" for every point in the editor: interaction point only, a ped (30 common models or any model name, optional animation such as clipboard, guard, smoking, phone) or an object (24 common props or any model name).
- 3D placement of points: the editor hides, a see-through preview of the ped / object (or a marker for a plain point) follows the camera; mouse wheel or arrows turn it, Shift + wheel lifts it, E places it, Backspace cancels, with bxnde key hints.
- Peds and objects are local entities, spawned within 80 m and visible to every player; points with a ped or object draw no ground marker.

### Files
- `README.md`
- `client/modules/displays.lua` (new)
- `client/modules/nui.lua`
- `client/modules/placement.lua`
- `client/modules/points.lua`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `server/modules/jobs.lua`
- `types/jobscreator.lua`
- `web/*`

## [0.10.1] - 2026-12-12

Requires bxnde-bridge >= 0.11.1.

### Fixed
- Selecting a job menu entry could freeze the game with the cursor in the middle of the screen: menu actions now run in their own thread.

### Files
- `client/modules/menu.lua`
- `fxmanifest.lua`

## [0.10.0] - 2026-12-12

Requires bxnde-bridge >= 0.11.0.

### Changed
- The job interaction menu is drawn by the bridge: list style as a context menu (`Bridge.ShowContext`), radial style as a wheel (`Bridge.ShowRadial`), with player / vehicle groups, calls and personal settings as submenus. It follows the provider chosen in `/bridgeconfig` (built-in bxnde UI or ox_lib).
- Invoice and license forms use `Bridge.Input`; the license check shows a read-only context menu.
- Selecting a call in the menu sets the waypoint to it.
- Soft UI sounds in every window.

### Removed
- The own job menu and license windows of the resource (replaced by the bridge menus).

### Files
- `README.md`
- `client/modules/dispatch.lua`
- `client/modules/menu.lua`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `web/*`

## [0.9.1] - 2026-12-12

Requires bxnde-bridge >= 0.10.0.

### Changed
- Moving a boss menu point and selecting a door show the bxnde key hints instead of the GTA help text.

### Fixed
- The editor could freeze or stop reacting to clicks, most often after opening the settings: windows no longer catch clicks or the Escape key while they close, server requests always get an answer, and the statistics page shows a retry button instead of loading forever.
- The window keeps the mouse when another resource takes the NUI focus while it is open.
- The nearby players list of the boss menu no longer breaks on an empty answer.

### Files
- `README.md`
- `client/modules/nui.lua`
- `client/modules/placement.lua`
- `client/modules/work.lua`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `web/*`

## [0.9.0] - 2026-12-12

### Added
- Job menu for job members: F6 by default (rebindable), `/jobmenu`, a radial menu entry when a radial menu runs and target options on players and vehicles when ox_target or qb-target runs. The server sets the default style (side list or radial wheel); players can pick their own style with the gear in the menu if allowed.
- Job menu actions, enabled per job and limited by grade: cuff / uncuff, escort, put in / take out of vehicle, search, send bill, revive, heal, issue / revoke / check licenses, repair, clean, lockpick, impound, flatbed load / unload, panic button and calls. Presets for police, medic, mechanic and service jobs.
- Dispatch: call command (`/hivas <job> <message>`), panic button, colleague blips while on duty, alerts shared with other jobs, call list with waypoint.
- Payroll: framework salaries or pay based on duty time, optionally from the society account. Worked hours of the last 7 days and the current shift are shown in the boss menu.
- Licenses per job (with optional item), stored in the database.
- Lockable job doors, picked by aiming in game, double doors supported.
- New point types: armory (equipment with a per shift limit, paid by the society), collecting spot (tool, amount range, animation, cooldown), processing (inputs to outputs in batches), workbench (recipes by grade), buyer (prices, society share) and elevator / passage (several destinations, public option, with vehicle).
- Wardrobe: uniform per grade, saved from the current clothes, separately for male and female characters.
- Garage vehicles: livery, primary and secondary colour, fixed plate, extras and full tuning.
- New server exports: HasLicense, GetLicenses, GiveLicense, RevokeLicense, SendAlert, GetWorkedTime, GetShiftTime, IsCuffed, SetCuffed, SetDoorLocked.
- New client exports: OpenJobMenu, GetMenuStyle, GetAlerts.
- New events: `bxnde-jobscreator:server:menuAction`, `:alert`, `:licenseGiven`, `:licenseRevoked`, `:doorToggled`, `:shiftStarted`, `:shiftEnded`, `:paycheck`, `:collected`, `:crafted`, `:sold`, `bxnde-jobscreator:client:alertReceived`, `:cuffed`.
- New tables: `bxnde_jobscreator_licenses`, `bxnde_jobscreator_shifts` (created automatically).
- New Settings page: Job menu (opening, style, key, target and radial integration, calls, action distances, cuff item, bill limit, durations) and the duty pay interval.
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish and Arabic. The language picker of the settings lists all of them.

### Changed
- In the full screen layout every element is larger, scaled to the screen.
- Editor tabs: Job menu, Dispatch & pay and Doors; the point type grid uses more columns on wide windows.

### Fixed
- The garage editor and other collapsible sections stayed invisible after opening.
- The label of a select with a description overlapped its value.
- A missing key of a language falls back to the English text instead of showing the raw key.

### Files
- `client/modules/actions.lua`
- `client/modules/api.lua`
- `client/modules/dispatch.lua` (new)
- `client/modules/doors.lua` (new)
- `client/modules/menu.lua` (new)
- `client/modules/nui.lua`
- `client/modules/points.lua`
- `client/modules/restraint.lua` (new)
- `client/modules/work.lua` (new)
- `fxmanifest.lua`
- `locales/ar.json` (new)
- `locales/cs.json` (new)
- `locales/de.json` (new)
- `locales/en.json`
- `locales/es.json` (new)
- `locales/fr.json` (new)
- `locales/hu.json`
- `locales/it.json` (new)
- `locales/nl.json` (new)
- `locales/pl.json` (new)
- `locales/pt.json` (new)
- `locales/ro.json` (new)
- `locales/ru.json` (new)
- `locales/sv.json` (new)
- `locales/tr.json` (new)
- `README.md`
- `server/modules/actions.lua`
- `server/modules/admin.lua`
- `server/modules/api.lua`
- `server/modules/boss.lua`
- `server/modules/database.lua`
- `server/modules/doors.lua` (new)
- `server/modules/jobs.lua`
- `server/modules/licenses.lua` (new)
- `server/modules/menu.lua` (new)
- `server/modules/payroll.lua` (new)
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.8.1] - 2026-12-12

### Changed
- Click animation is darker, slower and smoother: the circle spreads gently and then fades out.
- Every page first shows the loader and plays its entrance animation only after the page and its data are fully loaded (minimum loader time so it never flickers).
- Glossy buttons look the same at every size; disabled buttons are plain grey instead of a faded glow; danger buttons use a calmer red.
- Integrations page: modules are listed with a label and a short description instead of the raw key (framework, notify, ...).
- Boss menu log and hiring pages and the job statistics wait for their first data behind the page loader.

### Files
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `web/*`

## [0.8.0] - 2026-12-12

### Added
- Many new server exports: GetJobLabel, GetJobGrades, GetJobPoints, SaveJob, DeleteJob, HasJob, IsBoss, IsOnDuty, GetEmployees, GetOnlineEmployees, CountOnline, NotifyJob, GetSocietyMoney, AddSocietyMoney, RemoveSocietyMoney, LogEvent, GetLogs, GetStats, GetLiveCounts, SendWebhook, HasWebhook, OpenEditor, Sync, GetSettings.
- New client exports: GetCreatorJobs, IsCreatorJob, GetPlayerJob, IsOnDuty, GetJobPoints, GetNearestPoint, SetWaypoint, GetOpenMenu, IsMenuOpen, CloseMenu.
- New events: `bxnde-jobscreator:server:event` (every logged action), `bxnde-jobscreator:server:jobSaved`, `bxnde-jobscreator:server:jobDeleted`, `bxnde-jobscreator:client:jobsUpdated`, `bxnde-jobscreator:client:menuOpened`, `bxnde-jobscreator:client:menuClosed`.
- Click animation on every panel: a soft circle spreads from the click point on buttons, tabs, menu items and list rows.
- Full API reference (exports and events) in README.md.

### Changed
- Tables follow the `bxnde_jobscreator_<purpose>` naming: `bxnde_jobscreator_settings`, `_jobs`, `_stats`, `_events`, `_boss`. Tables of older versions are renamed on start, the data is kept.
- `shared/defaults.lua` is escrowed.

### Files
- `README.md`
- `client/main.lua`
- `client/modules/api.lua` (new)
- `client/modules/nui.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `server/main.lua`
- `server/modules/api.lua` (new)
- `server/modules/database.lua`
- `server/modules/jobs.lua`
- `server/modules/migrate.lua` (new)
- `server/modules/stats.lua`
- `server/modules/webhooks.lua`
- `web/*`

## [0.7.0] - 2026-12-12

### Added
- Personal theme shared by every bxnde resource: the player's layout and colour are stored by bxnde-bridge on their machine, and a change in any window switches every other bxnde window too.
- Loader in the middle of a page while its font, logo or data is still loading, so the page appears at once instead of in pieces.

### Changed
- New default look: plain slate palette, Montserrat 700, glowing light blue headings, glossy buttons, 16 px corners.
- A picked colour (anything but the default blue) recolours the whole window: surfaces, borders, muted text, frame and glow. Larger, glowing colour swatches.
- Settings pages show every section below the other, toggles one per line, layouts one per line with a preview.
- Scrollbar thumb fades out at both ends and takes the accent colour.
- Info boxes use the accent colour.

### Added (job creator)
- Theme page in the boss menu.
- Discord messages use the same card layout as the server bot: heading with emoji, job name, quoted rows (actor, target, amount, job), footer with the brand, "Job log" and the time.
- Settings for the webhook footer brand (empty uses sv_projectName) and the frame colour.

### Fixed (job creator)
- Charts no longer leave empty space under them in their cards.

### Files
- `client/modules/nui.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/boss.lua`
- `server/modules/settings.lua`
- `server/modules/webhooks.lua`
- `shared/defaults.lua`
- `web/*`

## [0.6.1] - 2026-12-12

### Changed
- Cards, rows, toggles and add tiles keep their natural height again instead of stretching to the bottom of the window; the window background shows below them. Only charts fill the free space.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.6.0] - 2026-12-12

### Added
- Boss menu rebuilt as a full window with eight pages:
  - Overview: employees, online, on duty, payroll and balance, a 14-day activity chart, an online / on-duty chart, the most active members and the latest events.
  - Employees: search and filters, duty state, rank change, firing and bonus payments from the society account.
  - Hiring: nearby players with the starting rank and its salary.
  - Ranks: rename ranks, change salaries and boss rights, add and remove empty ranks.
  - Points: GPS waypoint, move a point by walking to the new place (the server reads the position), exact coordinates, garage vehicle spawn, reset to the place set in the editor.
  - Finances: deposit, withdraw, payroll per rank and a 7-day balance chart.
  - Log: every event of the job with filters, name search and paging.
  - Discord: own webhook per job with selectable events, test message and a live preview.
- Discord messages use the Components V2 layout (accent container, text blocks, logo, timestamps) and fall back to a classic embed when a webhook does not accept it.
- New settings: top rank only, rank editing with a salary limit, point moving with a radius limit, webhooks, bonuses with a limit.
- New logged events: bonus, ranks changed, point moved.
- `bxnde_job_boss` table (created automatically).

### Fixed
- Text fields no longer show a white outline around the field and the text when focused; only the soft accent border remains. Spell check underlines are off.
- Windows have a fixed size again; the pages fill them instead. Settings pages are split into two columns of cards that reach the bottom of the window, and rows share the free height.
- Every layout (dock, full screen, icon rail, floating, cyberpunk) is built from the same parts as the classic one, without empty side columns. Switching the layout no longer freezes the opening animation.
- New `AddTile`, `SettingsColumns` and `.bx-card` building blocks.
- Editor lists (ranks, points, blips, job list) fill the window with an add tile.

### Files
- `client/modules/nui.lua`
- `client/modules/placement.lua` (new)
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `server/modules/boss.lua`
- `server/modules/database.lua`
- `server/modules/settings.lua`
- `server/modules/stats.lua`
- `server/modules/webhooks.lua` (new)
- `shared/defaults.lua`
- `web/*`

## [0.5.1] - 2026-12-12

### Changed
- Centered windows size themselves to their content: short pages no longer leave empty space at the bottom, long pages grow up to the maximum height and scroll. The height glides when switching pages.
- Scroll areas fade out only where content is hidden.
- The unsaved changes card was removed from the settings sidebar (changed rows, menu dots and the toolbar tag still show them); the commands card sits at the bottom of the sidebar.

## [0.5.0] - 2026-12-12

### Added
- X close button in the top right corner of the editor and the settings panel.
- Description for every setting.

### Changed
- Settings panels are laid out in rows: every setting is one full-width row with its name and description on the left and the control on the right, grouped under section headings. Related on/off options sit side by side in one card, changed rows are highlighted until saved.
- Every window has one solid background with its parts (sidebar, toolbar, content) in rounded containers inside it, in every layout.
- Smooth closing animation for every window, whether it is closed with the X button or with Escape.
- Smooth mouse wheel scrolling in every scrollable area.
- New scrollbar: thin, transparent track, blue thumb fading out towards its end.
- The discard button uses a reset icon, so it cannot be mistaken for closing.

### Fixed
- Windows closed instantly without their exit animation.

## [0.4.1] - 2026-12-12

### Fixed
- Interaction points did not react to the E key (key loop now starts first, also reads the disabled key state, no NUI focus check).
- A crashing view no longer leaves the cursor on screen: the error is shown with a close button and written to the server log.
- Opening the settings panel from the editor with empty lists coming from Lua.

## [0.4.0] - 2026-12-12

### Added
- Home page in the editor with the global activity: online and on-duty totals, a ranking of every job by activity (events, shifts, online, staff), daily activity, event types, recent events and who is online now.
- Separate settings panel. It opens from the editor's Settings button (with a back button) or directly with `/jobscreatorconfig`, and has 8 categories: General, Permissions, Points and blips, Garage, Boss menu and shop, Statistics, Appearance, Integrations.
- New settings:
  - point marker on/off and its type (chevron, cylinder, ring);
  - short-range blips;
  - employee-only blips shown only on duty;
  - give keys and put the player into the spawned vehicle;
  - maximum job vehicles out per player;
  - maximum withdrawal per transaction;
  - show or hide offline employees in the boss menu;
  - turn statistics collection off.
- Events now store who did them (e.g. `Boss → Employee`).
- Cyberpunk layout: cut corners, top HUD bar, numbered tabs.
- The unsaved changes dialog lists exactly what is not saved; the toolbar badge shows the same list on hover.

### Changed
- Fewer charts:
  - the job Statistics tab is KPI tiles, one trend chart, a grade table and the recent events;
  - the General tab has no charts.
- Layouts only change the arrangement and shape; the colours always come from the accent.
- The Classic layout is more rounded.
- The Appearance page fills the screen: large layout cards, accent, logo, a live preview and the windows it applies to.

### Fixed
- The E key did nothing on points with some interaction providers (the key is now handled by the bridge).
- Closing the editor always reported unsaved changes after saving.
- The wardrobe point could not read its mode.

## [0.3.0] - 2026-12-11

### Added
- Statistics tab for every job: KPI tiles, online and on-duty chart (24h / 7d / 30d), employees per grade, presence, activity over 14 days, society balance, grade table with payroll.
- Dashboard with charts across all factions: employees per job, online split, most active factions.
- Fuller General tab: summary tiles, salary chart, point type chart and point checklist.
- HUD and minimap are hidden while any panel is open.
- Statistics settings: sample interval and retention.
- Online employees of an edited framework job are refreshed immediately after saving or restoring.
- Lua language server type definitions (`types/`).

### Changed
- Panels are more opaque, so they are easier to read over the game.
- Codebase fully documented in English with annotations.

### Fixed
- Pressing Tab no longer draws a focus outline around elements.

## [0.2.0] - 2026-12-11

### Added
- The framework's own jobs are listed and can be edited (the framework files are not modified).
- Restore button: an edited framework job returns to the original without a restart.
- Duplicate job, search and filter (all / own / framework).
- `/jobscreatorconfig` command: opens the settings directly (the name can be changed).

### Changed
- New look (editor, boss menu, shop, garage).
- Smooth animations: window open/close, tab and page changes, sliding tab highlight, collapsible points, staggered cards.
- Scrollable lists fade out at the bottom.

### Fixed
- A dark full-screen layer was visible even when no window was open.

## [0.1.0] - 2026-12-11

### Added
- First release.
- In-game editor (`/jobscreator`): jobs, grades, points, blips, settings.
- Points: duty, boss menu, stash, wardrobe, garage, shop.
- Boss menu: employees, hiring, grade change, firing, society account.
- All integrations through bxnde-bridge.
- Hungarian and English.
