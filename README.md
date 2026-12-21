<div align="center">

# bxnde-jobscreator

**Create complete jobs in game — grades, duty, boss menu, stash, garage, shop, crafting and a full job menu.**

![version](https://img.shields.io/badge/version-0.13.3-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Job creator with a fully in-game editor. There is no config file: everything is set on the `/jobscreator` panel.

## Features

- Create, edit and delete jobs in game (changes apply immediately, no restart)
- The framework's own jobs are listed and can be edited too, and restored to the original at any time
- Grades with salary and boss flag
- Points: duty, boss menu, stash (shared or personal), wardrobe (own outfits, job outfits or a uniform per grade), garage, shop, armory (per shift limit), collecting spot, processing, workbench (recipes), buyer, elevator / passage
- Every point can show a ped (with an optional animation) or an object instead of a marker, and can be placed in 3D in the editor: a see-through preview follows the camera, the mouse wheel turns it, Shift + wheel lifts it, E places it
- Job menu (F6 by default, `/jobmenu`, radial menu entry, target menu on players and vehicles): cuff, escort, put in / take out of vehicle, search, bill, revive, heal, licenses, repair, clean, lockpick, impound, flatbed, panic button, calls. Actions are enabled per job and limited by grade; players can pick a list or radial style for themselves. The menu, its forms and the license check are drawn by bxnde-bridge (built-in bxnde UI or ox_lib)
- Dispatch: call command (`/hivas <job> <message>` by default), panic button, colleagues on the map, alerts shared with other jobs
- Payroll: framework salaries, or pay based on duty time (optionally from the society account)
- Licenses issued, revoked and checked by jobs; lockable job doors (double doors too)
- Job vehicles with livery, colours, fixed plate, extras and full tuning
- Blips (for everyone or only for employees)
- Statistics for every job: online and on-duty history, employees per grade, presence, payroll, society balance and 14 days of activity
- Dashboard with charts across all factions
- Boss menu: employees (online and offline), hiring, grade change, firing, society account
- Garage: job vehicles with keys and fuel, returning
- Shop: cash, bank or society account
- 5 layouts, accent colours and a custom logo (shared with bxnde-bridge)
- HUD and minimap are hidden while a panel is open
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish, Arabic (missing keys fall back to English)

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.21.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-jobscreator` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-jobscreator`. Keep the folder name `bxnde-jobscreator`: exports and events use it.
3. **Install bxnde-bridge** 0.21.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-jobscreator
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-jobscreator.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-jobscreator:resetperms`.
6. **Start the server.** No SQL import: the `bxnde_jobscreator_*` tables are created automatically. The console shows `[bxnde-jobscreator] started (v0.12.7)`.

   | Table | Content |
   |---|---|
   | `bxnde_jobscreator_settings` | Settings of the resource |
   | `bxnde_jobscreator_jobs` | Jobs made or edited in the editor |
   | `bxnde_jobscreator_stats` | Periodic snapshots (employees, online, on duty, balance) |
   | `bxnde_jobscreator_events` | Job log (hire, fire, duty, purchases...) |
   | `bxnde_jobscreator_boss` | Data the bosses manage (Discord webhook) |
   | `bxnde_jobscreator_licenses` | Licenses issued by jobs |
   | `bxnde_jobscreator_shifts` | Duty shifts (worked time, duty based pay) |
7. **Set it up in game**:
   - `/jobscreator`: make a job (grades, duty, boss menu, stash, garage, shop, crafting...).
   - `/jobscreatorconfig`: settings. Players: `/jobmenu` or **F6**.

**Updating**: download the new version, replace the `bxnde-jobscreator` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Commands

- `/jobscreator`: editor
- `/jobscreatorconfig`: opens the settings directly
- `/jobmenu` or **F6**: job menu of the own job (players can rebind F6 in the FiveM key bindings)
- `/hivas <job> <message>`: calls a job (for example `/hivas police Shots fired`)

The names and the default key can be changed on the Settings page (Job menu). When a radial menu runs (qs-radialmenu, the built-in bxnde radial or ox_lib, chosen in `/bridgeconfig`), a "Job menu" entry is added to it; when ox_target or qb-target runs, the actions also appear when aiming at players and vehicles.

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `jobs` | Create and save jobs in the editor. |
| `delete` | Delete jobs for good. |
| `stats` | View the statistics of the jobs. |

The `bxnde-jobscreator.admin` ACE and the server console may always do everything. `bxnde-jobscreator:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-jobscreator.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-jobscreator:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

Open files (not escrowed):
- `client/custom.lua`, `server/custom.lua`: hooks (duty, hiring, shop, vehicle spawn, custom wardrobe, plate, `OnSecurityViolation`)
- `locales/*.json`: texts

## Server exports

```lua
local jc = exports['bxnde-jobscreator']

-- Jobs
jc:GetJobs()                                  -- table<name, CreatorJob>
jc:GetJob('mechanic')                         -- CreatorJob | nil
jc:IsCreatorJob('mechanic')                   -- boolean
jc:GetJobLabel('mechanic')                    -- 'Mechanic' (creator or framework job)
jc:GetJobGrades('mechanic')                   -- CreatorGrade[]
jc:GetJobPoints('mechanic', 'stash')          -- CreatorPoint[] (type optional)
jc:SaveJob(data)                              -- validates like the editor, returns the stored job
jc:DeleteJob('mechanic')                      -- boolean

-- Players
jc:HasJob(source, 'mechanic', 2)              -- job (optional) and minimum grade (optional)
jc:IsBoss(source, 'mechanic')                 -- boss grade of a creator job
jc:IsOnDuty(source)
jc:GetEmployees('mechanic')                   -- every employee, offline too
jc:GetOnlineEmployees('mechanic', true)       -- sources, true = on duty only
jc:CountOnline('mechanic', true)
jc:NotifyJob('mechanic', 'Meeting at 8', 'info', true)

-- Society account (logged like the boss menu)
jc:GetSocietyMoney('mechanic')
jc:AddSocietyMoney('mechanic', 5000, source)  -- actor: source or a name
jc:RemoveSocietyMoney('mechanic', 5000, 'Tax office')

-- Log, statistics, webhook
jc:LogEvent('mechanic', 'purchase', 1200, source)   -- kinds: see the event below
jc:GetLogs('mechanic', 'hire', 'John', 1)     -- { rows, total, pageSize }, kind/search/page optional
jc:GetStats('mechanic', 14)                   -- chart data of the last days
jc:GetLiveCounts()                            -- employees / online / on duty of every job
jc:SendWebhook('mechanic', 'bonus', 500, 'John Doe')
jc:HasWebhook('mechanic')

-- Other
-- Licenses (target: source or character identifier)
jc:HasLicense(source, 'weapon')
jc:GetLicenses(source)                        -- { license, job, issued_by, issued_at }[]
jc:GiveLicense(source, 'weapon', 'police')
jc:RevokeLicense(source, 'weapon')

-- Dispatch, duty, restraint, doors
jc:SendAlert('police', 'Robbery', 'Fleeca bank', coords, 'call')   -- blip + notification to the on-duty members
jc:GetWorkedTime('police', 7)                 -- worked seconds per identifier
jc:GetShiftTime(source)                       -- seconds of the current shift (0 = off duty)
jc:IsCuffed(source)
jc:SetCuffed(source, true)
jc:SetDoorLocked('police', doorId, true)

jc:OpenEditor(source, 'jobs')                 -- 'jobs' | 'settings', permission is checked
jc:Sync(source)                               -- resend the jobs (nil = everyone)
jc:GetSettings()
```

## Client exports

```lua
local jc = exports['bxnde-jobscreator']

jc:GetCreatorJob('mechanic')                  -- synced job (label, points, blips)
jc:GetCreatorJobs()
jc:IsCreatorJob('mechanic')
jc:GetPlayerJob()                             -- job of the local player when it is a creator job
jc:IsOnDuty()
jc:GetJobPoints('mechanic', 'garage')
jc:GetNearestPoint('stash')                   -- point, distance (own job)
jc:SetWaypoint(pointId)                       -- GPS to a point of the own job
jc:GetOpenMenu()                              -- 'admin' | 'config' | 'boss' | 'shop' | 'garage' | nil
jc:IsMenuOpen()
jc:CloseMenu()
jc:OpenJobMenu()                              -- job menu in the player's style
jc:GetMenuStyle()                             -- 'list' | 'radial'
jc:GetAlerts()                                -- active calls and panic alerts
```

## Events

Server (`AddEventHandler`):

```lua
-- Every logged action. kind: hire, fire, promote, duty_on, duty_off, purchase, deposit,
-- withdraw, vehicle, bonus, rank_edit, point_move, armory, license, bill, impound, panic. actor: name (or "A → B"), src: player or nil.
AddEventHandler('bxnde-jobscreator:server:event', function(job, kind, amount, actor, src) end)

AddEventHandler('bxnde-jobscreator:server:jobSaved', function(name, job, isNew) end)
AddEventHandler('bxnde-jobscreator:server:jobDeleted', function(name) end)

-- Job menu, dispatch, licenses, doors
AddEventHandler('bxnde-jobscreator:server:menuAction', function(src, action, target, job) end)
AddEventHandler('bxnde-jobscreator:server:alert', function(job, alert) end)          -- { kind, title, message, coords }
AddEventHandler('bxnde-jobscreator:server:licenseGiven', function(identifier, license, job) end)
AddEventHandler('bxnde-jobscreator:server:licenseRevoked', function(identifier, license) end)
AddEventHandler('bxnde-jobscreator:server:doorToggled', function(job, doorId, locked, src) end)

-- Shifts and pay
AddEventHandler('bxnde-jobscreator:server:shiftStarted', function(src, job) end)
AddEventHandler('bxnde-jobscreator:server:shiftEnded', function(src, job, seconds) end)
AddEventHandler('bxnde-jobscreator:server:paycheck', function(src, job, amount) end)

-- Work points
AddEventHandler('bxnde-jobscreator:server:collected', function(src, job, item, amount) end)
AddEventHandler('bxnde-jobscreator:server:crafted', function(src, job, item, amount) end)
AddEventHandler('bxnde-jobscreator:server:sold', function(src, job, item, amount, total) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-jobscreator:client:jobsUpdated', function(jobs) end)
AddEventHandler('bxnde-jobscreator:client:menuOpened', function(view) end)
AddEventHandler('bxnde-jobscreator:client:menuClosed', function(view) end)
AddEventHandler('bxnde-jobscreator:client:refresh', function() end)  -- jobs or own job changed
AddEventHandler('bxnde-jobscreator:client:alertReceived', function(alert) end)
AddEventHandler('bxnde-jobscreator:client:cuffed', function(cuffed) end)
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
