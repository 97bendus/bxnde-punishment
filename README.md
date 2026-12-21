<div align="center">

# bxnde-punishment

**Community service with tasks in a zone — rules quiz, service broom, permissions per action, quick chat command, several Discord webhooks.**

![version](https://img.shields.io/badge/version-1.10.1-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Community service: assign, adjust (+/-) and release in game, task spots in a zone, tools and tickets as items. There is no config file: everything is set on the `/kozmunkaconfig` panel.

## Features

- **Assign** community service to an online player (or an offline one by identifier) with a reason; an existing community service grows by the amount
- **Quick assign from the chat**: `/kozi [id] [amount] [reason]` (name editable, can be switched off)
- **Adjust** with +/- values: negative takes tasks off (e.g. **-50**), positive adds; quick buttons in the panel
- **Release**, history, log
- **Discord names** next to the in-game names (players and staff members) in the panel and in the Discord logs, from the Discord names of bxnde-bridge (0.22.0 or newer; /bridgeconfig → General → Discord names)
- **History page**: every entry of every player (assignments, changes, releases, tasks, escapes...) with the staff member who did it, search, filters (event, staff member, time) and pages
- **Permission per action**: settings, panel, quick assign, assign, offline assign, increase, decrease, release, log, acting on themselves. Each rule takes ACE permissions, framework groups and jobs (`police` or `police:2` = grade 2 and up)
- Assignment limit per job
- **Several Discord webhooks**, each with its own name, colour and categories (assign, quick assign, adjust, release, complete, ticket, escape, quiz, task, settings saved, security)
- Limits: min / max assignment, lowest (negative) and highest adjustment, max remaining tasks
- **Realistic tasks**: litter, leaves and weeds are spread all over the zone (count and spread editable); **every piece is 1 task**: picked up, swept or pulled out (animation, progress bar). A new piece appears somewhere else for every one done
- **Next piece easy to find**: only one blip, on the nearest piece (blue, green when you are there), a sound and a small marker over the pieces; with qs-textui, bxnde-interface or sleepless_interact each piece shows a 3D prompt instead. The zone blip is off by default
- **Server side security** (own settings page): per-player session token on every request, rate limit / spam protection, payload checks (size, depth, numbers), unknown trigger detection, server-made pieces (a client cannot send its own), one-time task tokens with server measured time and distance, tasks-per-minute limit, shop distance check. Violations are logged (console + Discord "security" category) and can kick or add penalty tasks
- **Rules quiz**: every 1-1.5 minutes a question about the server rules; a right answer takes 10 % of the remaining tasks off, a wrong one does nothing (questions, timing and reward editable, 40 default questions in Hungarian and English)
- **Shop NPC** in the zone: brooms, tickets or any other item for cash, bank money or the premium points of `bxnde-premium-shop`, with the item pictures and what each one does; price, money and space checked by the server
- **Guide window** when a player gets community service: the spot, the work, the zone penalty, the quiz and the shop explained once per sentence
- Zone: leaving it teleports back with a penalty (checked by the server too)
- Restrictions during community service: weapons, fighting, vehicles, sprinting
- Items:
  - **Service broom**: given automatically when the service starts and taken back when it ends; works only with its community service metadata (a shop broom does not count)
  - **Tools** (passive, the best one works): faster tasks, a multiplier, a chance of one more task; all of them are taken when the service ends (shop ones too)
  - **Tickets** (used up): negative or positive value (e.g. -50), lower limit and limit per community service
- Continues after a disconnect, a character switch or a resource restart: the server sends the full state again until the client confirms it, so nobody loses the HUD or walks away
- HUD in the bxnde look: remaining tasks, progress, done / total / pieces, next piece (green at it), active tool
- 6 layouts, accent colours and a custom logo
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish, Arabic (missing keys fall back to English)

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.29.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-punishment` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-punishment`. Keep the folder name `bxnde-punishment`: exports and events use it.
3. **Install bxnde-bridge** 0.29.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-punishment
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-punishment.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-punishment:resetperms`.
6. **Items**: register the items in your inventory, see [Items](#items) below.
7. **Start the server.** No SQL import: the `bxnde_punishment_*` tables are created automatically. The console shows `[bxnde-punishment] started (v1.3.0)`.
8. **Set it up in game**:
   - `/kozmunkaconfig`: area, task spots, items, quiz questions, permissions, Discord webhooks.
   - `/kozmunka` opens the community service panel, `/kozi [id] [amount] [reason]` gives community service from the chat (all names can be changed).

**Updating**: download the new version, replace the `bxnde-punishment` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Items

Community service items. All of them are optional, but the **service broom** is given automatically when the service starts, so register at least that one. Names, effects and values can be changed on the **Items** page of `/kozmunkaconfig`.

| Item | Label | Weight | Usable | Note |
|---|---|---|---|---|
| `service_broom` | Service broom | 1500 | no | Given automatically when the service starts, taken back when it ends. Only a broom with the community service metadata (`punishment = true`) works; a shop broom does not count. Unique (one per slot, keeps its metadata). |
| `service_broom_1` | Broom (level 1) | 1500 | no | Tool: 15 % faster tasks |
| `service_broom_2` | Broom (level 2) | 1500 | no | Tool: 30 % faster, 10 % chance of one more task |
| `service_broom_3` | Broom (level 3) | 1500 | no | Tool: 45 % faster, 20 % chance of one more task |
| `golden_broom` | Golden broom | 1800 | no | Tool: 60 % faster, every task counts twice, 25 % chance of one more |
| `service_ticket` | Community service ticket | 50 | yes | Use it during the service: 50 tasks fewer |
| `service_ticket_small` | Small community service ticket | 50 | yes | Use it during the service: 10 tasks fewer |

Item images (PNG, 256×256) are in the `install/` folder of `bxnde-punishment`. Copy them into the image folder of your inventory (paths below).

The script talks to the inventory only through bxnde-bridge, so any inventory the bridge supports works. Pick yours:

<details>
<summary><b>qs-inventory</b></summary>

Either add them in game with the **Item Creator** of qs-inventory (name, label, weight, image, description as in the table), or in `qs-inventory/shared/items.lua`:

```lua
['service_broom'] = { name = 'service_broom', label = 'Service broom', weight = 1500, type = 'item', image = 'service_broom.png', unique = true, useable = false, shouldClose = true, description = 'Community service broom, taken back when the service ends' },
['service_broom_1'] = { name = 'service_broom_1', label = 'Broom (level 1)', weight = 1500, type = 'item', image = 'service_broom_1.png', unique = false, useable = false, shouldClose = true, description = '15 % faster tasks' },
['service_broom_2'] = { name = 'service_broom_2', label = 'Broom (level 2)', weight = 1500, type = 'item', image = 'service_broom_2.png', unique = false, useable = false, shouldClose = true, description = '30 % faster, 10 % chance of one more task' },
['service_broom_3'] = { name = 'service_broom_3', label = 'Broom (level 3)', weight = 1500, type = 'item', image = 'service_broom_3.png', unique = false, useable = false, shouldClose = true, description = '45 % faster, 20 % chance of one more task' },
['golden_broom'] = { name = 'golden_broom', label = 'Golden broom', weight = 1800, type = 'item', image = 'golden_broom.png', unique = false, useable = false, shouldClose = true, description = '60 % faster, every task counts twice, 25 % chance of one more' },
['service_ticket'] = { name = 'service_ticket', label = 'Community service ticket', weight = 50, type = 'item', image = 'service_ticket.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 50 tasks fewer' },
['service_ticket_small'] = { name = 'service_ticket_small', label = 'Small community service ticket', weight = 50, type = 'item', image = 'service_ticket_small.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 10 tasks fewer' },
```

Images: `qs-inventory/html/images/` (2.x) or `qs-inventory/web/dist/images/` (3.x). Restart qs-inventory after adding items.

</details>

<details>
<summary><b>ox_inventory</b> (also Qbox / qbx_core)</summary>

`ox_inventory/data/items.lua`:

```lua
['service_broom'] = { label = 'Service broom', weight = 1500, stack = false, close = true, description = 'Community service broom, taken back when the service ends' },
['service_broom_1'] = { label = 'Broom (level 1)', weight = 1500, stack = true, close = true, description = '15 % faster tasks' },
['service_broom_2'] = { label = 'Broom (level 2)', weight = 1500, stack = true, close = true, description = '30 % faster, 10 % chance of one more task' },
['service_broom_3'] = { label = 'Broom (level 3)', weight = 1500, stack = true, close = true, description = '45 % faster, 20 % chance of one more task' },
['golden_broom'] = { label = 'Golden broom', weight = 1800, stack = true, close = true, description = '60 % faster, every task counts twice, 25 % chance of one more' },
['service_ticket'] = { label = 'Community service ticket', weight = 50, stack = true, close = true, description = 'During community service: 50 tasks fewer' },
['service_ticket_small'] = { label = 'Small community service ticket', weight = 50, stack = true, close = true, description = 'During community service: 10 tasks fewer' },
```

Images: `ox_inventory/web/images/`. Usable items are registered by the script, no `server.export` needed.

</details>

<details>
<summary><b>qb-inventory / QBCore</b></summary>

`qb-core/shared/items.lua`:

```lua
service_broom = { name = 'service_broom', label = 'Service broom', weight = 1500, type = 'item', image = 'service_broom.png', unique = true, useable = false, shouldClose = true, description = 'Community service broom, taken back when the service ends' },
service_broom_1 = { name = 'service_broom_1', label = 'Broom (level 1)', weight = 1500, type = 'item', image = 'service_broom_1.png', unique = false, useable = false, shouldClose = true, description = '15 % faster tasks' },
service_broom_2 = { name = 'service_broom_2', label = 'Broom (level 2)', weight = 1500, type = 'item', image = 'service_broom_2.png', unique = false, useable = false, shouldClose = true, description = '30 % faster, 10 % chance of one more task' },
service_broom_3 = { name = 'service_broom_3', label = 'Broom (level 3)', weight = 1500, type = 'item', image = 'service_broom_3.png', unique = false, useable = false, shouldClose = true, description = '45 % faster, 20 % chance of one more task' },
golden_broom = { name = 'golden_broom', label = 'Golden broom', weight = 1800, type = 'item', image = 'golden_broom.png', unique = false, useable = false, shouldClose = true, description = '60 % faster, every task counts twice, 25 % chance of one more' },
service_ticket = { name = 'service_ticket', label = 'Community service ticket', weight = 50, type = 'item', image = 'service_ticket.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 50 tasks fewer' },
service_ticket_small = { name = 'service_ticket_small', label = 'Small community service ticket', weight = 50, type = 'item', image = 'service_ticket_small.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 10 tasks fewer' },
```

Images: `qb-inventory/html/images/`.

</details>

<details>
<summary><b>ESX</b> (es_extended default inventory)</summary>

Run once in your database:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
  ('service_broom', 'Service broom', 2, 0, 1),
  ('service_broom_1', 'Broom (level 1)', 2, 0, 1),
  ('service_broom_2', 'Broom (level 2)', 2, 0, 1),
  ('service_broom_3', 'Broom (level 3)', 2, 0, 1),
  ('golden_broom', 'Golden broom', 2, 0, 1),
  ('service_ticket', 'Community service ticket', 1, 0, 1),
  ('service_ticket_small', 'Small community service ticket', 1, 0, 1);
```

Images: the image folder of your inventory UI.

</details>

<details>
<summary><b>codem-inventory</b></summary>

`codem-inventory/config/itemlist.lua` (same fields as QBCore):

```lua
['service_broom'] = { name = 'service_broom', label = 'Service broom', weight = 1500, type = 'item', image = 'service_broom.png', unique = true, useable = false, shouldClose = true, description = 'Community service broom, taken back when the service ends' },
['service_broom_1'] = { name = 'service_broom_1', label = 'Broom (level 1)', weight = 1500, type = 'item', image = 'service_broom_1.png', unique = false, useable = false, shouldClose = true, description = '15 % faster tasks' },
['service_broom_2'] = { name = 'service_broom_2', label = 'Broom (level 2)', weight = 1500, type = 'item', image = 'service_broom_2.png', unique = false, useable = false, shouldClose = true, description = '30 % faster, 10 % chance of one more task' },
['service_broom_3'] = { name = 'service_broom_3', label = 'Broom (level 3)', weight = 1500, type = 'item', image = 'service_broom_3.png', unique = false, useable = false, shouldClose = true, description = '45 % faster, 20 % chance of one more task' },
['golden_broom'] = { name = 'golden_broom', label = 'Golden broom', weight = 1800, type = 'item', image = 'golden_broom.png', unique = false, useable = false, shouldClose = true, description = '60 % faster, every task counts twice, 25 % chance of one more' },
['service_ticket'] = { name = 'service_ticket', label = 'Community service ticket', weight = 50, type = 'item', image = 'service_ticket.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 50 tasks fewer' },
['service_ticket_small'] = { name = 'service_ticket_small', label = 'Small community service ticket', weight = 50, type = 'item', image = 'service_ticket_small.png', unique = false, useable = true, shouldClose = true, description = 'During community service: 10 tasks fewer' },
```

Images: the item image folder of codem-inventory.

</details>

<details>
<summary><b>tgiann-inventory, core_inventory, origen_inventory, ak47_inventory</b></summary>

These use the item list of your framework (or their own list in the same format). Add the items in the **QBCore** format above on QBCore / Qbox, in the **ox_inventory** format where the inventory reads ox items, or with the **ESX** SQL on ESX, then copy the images into the image folder of the inventory.

</details>

## Commands

| Command | What it does |
|---|---|
| `/kozmunka` | Community service panel |
| `/kozmunkaconfig` | Settings |
| `/kozi [id] [amount] [reason]` | Quick assignment from the chat |
| `/kozmunkajegy [item]` | Use a ticket during community service (using the item works too) |
| `bxnde-punishment:resetperms` | Server console: reset every permission rule |

Every command name can be changed on the panel.

## Sanction table

With **Values → Sanction table** switched on, the panel gives community service by offense: the
staff member picks an offense and the amount comes from the table (1st, 2nd or 3rd offense,
counted from the earlier assignments of the same offense). `limits.maxAssign`, the job limits and
`limits.maxTotal` still apply: a bigger number in the table is cut to the maximum. With
**Table only** on, the panel has no typed amount and the quick command gives nothing.

The server downloads the table from the URL of the setting (JSON, every few minutes):

```json
{
  "groups": [
    { "name": "General", "rows": [
      { "code": "02", "offense": "DM", "first": "200", "second": "275", "third": "350", "note": "" },
      { "code": "32", "offense": "Real money trading", "first": "PERMA", "second": "PERMA", "third": "PERMA" }
    ] }
  ]
}
```

A plain list of rows works too. A cell that is not a number (`PERMA`) is shown in the panel, but
that offense cannot be given as community service.

Several offenses can be picked for one assignment: their amounts add up (each with its own
1st / 2nd / 3rd offense) and the sum is cut to the maximum. All of them are written into the reason
and the `sanction` column of the log (`02,05`).

## Permissions

Every action has its own rule on the **Permissions** page: a player matching any ACE, framework group or job of the rule may do it. Opening the panel alone does not allow assigning, changing or releasing.

| Action | Allows |
|---|---|
| `config` | Open and save the settings (only they see the permissions and the webhooks) |
| `panel` | Open the community service panel |
| `quick` | `/kozi` from the chat |
| `assign` | Assign from the panel |
| `offline` | Assign to an offline player |
| `increase` / `decrease` | Add tasks / take tasks off |
| `release` | End a community service at once |
| `history` | See the log and the history of the players |
| `self` | Act on their own community service |

The `bxnde-punishment.admin` ACE and the server console may always do everything. Settings saved by 1.0.x are converted automatically (the old admin rule goes to every action, the old job flags to the matching actions).

## Customisation

Open files (not escrowed):
- `server/custom.lua`: hooks (`CanAssign`, `CanAdjust`, `CanUseTicket`, `TaskCredit`, `OnServiceStarted`, `OnServiceEnded`, `OnShopBuy`, `OnSecurityViolation`)
- `client/custom.lua`: client hooks
- `locales/*.json`: texts

## Server exports

```lua
local cs = exports['bxnde-punishment']

cs:Assign(target, amount, reason)         -- target: server id or identifier; ok, error (no permission check)
cs:Adjust(identifier, delta, reason)      -- delta may be negative (-50)
cs:Release(identifier, reason)
cs:GetSentence(target)                    -- community service of a player or nil
cs:GetSentences()
cs:IsServing(source)
cs:Can(source, 'release')                 -- may the player do an action
cs:GetRights(source)                      -- every right of the player, maxAssign, job
cs:GetSettings()
cs:OpenPanel(source)                      -- permission checked
```

## Client exports

```lua
local cs = exports['bxnde-punishment']

cs:IsServing()
cs:GetService()                           -- remaining, task, tool... or nil
cs:IsOpen()                               -- a panel is open
cs:Close()
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-punishment:server:assigned', function(identifier, remaining, actor) end)
AddEventHandler('bxnde-punishment:server:started', function(src, sentence) end)
AddEventHandler('bxnde-punishment:server:ended', function(identifier, reason) end)   -- 'complete' | 'release'
AddEventHandler('bxnde-punishment:server:log', function(entry) end)                  -- every log row
AddEventHandler('bxnde-punishment:server:settingsSaved', function() end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-punishment:client:serviceStarted', function(data) end)
AddEventHandler('bxnde-punishment:client:serviceEnded', function(reason) end)
AddEventHandler('bxnde-punishment:client:menuOpened', function(view) end)  -- 'panel' | 'config'
AddEventHandler('bxnde-punishment:client:menuClosed', function(view) end)
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
