<div align="center">

# bxnde-punishment

**Community service with tasks in a zone — permissions per action, quick chat command, several Discord webhooks.**

![version](https://img.shields.io/badge/version-1.1.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Community service: assign, adjust (+/-) and release in game, task spots in a zone, tools and tickets as items. There is no config file: everything is set on the `/kozmunkaconfig` panel.

## Features

- **Assign** community service to an online player (or an offline one by identifier) with a reason; an existing community service grows by the amount
- **Quick assign from the chat**: `/kozi [id] [amount] [reason]` (name editable, can be switched off)
- **Adjust** with +/- values: negative takes tasks off (e.g. **-50**), positive adds; quick buttons in the panel
- **Release**, history, log
- **Permission per action**: settings, panel, quick assign, assign, offline assign, increase, decrease, release, log, acting on themselves. Each rule takes ACE permissions, framework groups and jobs (`police` or `police:2` = grade 2 and up)
- Assignment limit per job
- **Several Discord webhooks**, each with its own name, colour and categories (assign, quick assign, adjust, release, complete, ticket, escape, task, settings saved)
- Limits: min / max assignment, lowest (negative) and highest adjustment, max remaining tasks
- Tasks: sweeping, picking up trash, weeding at random spots of the zone (prop in hand, animation, progress bar)
- Zone: leaving it teleports back with a penalty (checked by the server too)
- Restrictions during community service: weapons, fighting, vehicles, sprinting
- Items:
  - **Tools** (passive, the best one works): faster tasks, a multiplier, a chance of one more task
  - **Tickets** (used up): negative or positive value (e.g. -50), lower limit and limit per community service
- Continues after a disconnect or restart (database)
- HUD: remaining tasks, progress, task, active tool
- 6 layouts, accent colours and a custom logo
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish, Arabic (missing keys fall back to English)

## Requirements

- `oxmysql`
- `bxnde-bridge` (framework, inventory, notify, progress and other integrations)

## Installation

```
ensure oxmysql
ensure your-framework
ensure bxnde-bridge
ensure bxnde-punishment
```

Tables are created automatically: `bxnde_punishment_settings`, `bxnde_punishment_sentences`, `bxnde_punishment_log`.

### Items (qs-inventory example, `qs-inventory/shared/items.lua`)

```lua
['kozmunka_sepru_1'] = { name = 'kozmunka_sepru_1', label = 'Broom (level 1)', weight = 1000, type = 'item', unique = false, useable = false, shouldClose = false, description = 'Community service tool' },
['kozmunka_sepru_2'] = { name = 'kozmunka_sepru_2', label = 'Broom (level 2)', weight = 1000, type = 'item', unique = false, useable = false, shouldClose = false, description = 'Community service tool' },
['kozmunka_sepru_3'] = { name = 'kozmunka_sepru_3', label = 'Broom (level 3)', weight = 1000, type = 'item', unique = false, useable = false, shouldClose = false, description = 'Community service tool' },
['arany_sepru']      = { name = 'arany_sepru', label = 'Golden broom', weight = 1000, type = 'item', unique = false, useable = false, shouldClose = false, description = 'Every task counts twice' },
['kozmunka_jegy']       = { name = 'kozmunka_jegy', label = 'Community service ticket', weight = 10, type = 'item', unique = false, useable = true, shouldClose = true, description = '-50 tasks' },
['kozmunka_jegy_kicsi'] = { name = 'kozmunka_jegy_kicsi', label = 'Small community service ticket', weight = 10, type = 'item', unique = false, useable = true, shouldClose = true, description = '-10 tasks' },
```

Names, effects and values can be changed on the **Items** page of the panel.

## Commands

| Command | What it does |
|---|---|
| `/kozmunka` | Community service panel |
| `/kozmunkaconfig` | Settings |
| `/kozi [id] [amount] [reason]` | Quick assignment from the chat |
| `/kozmunkajegy [item]` | Use a ticket during community service (using the item works too) |
| `bxnde-punishment:resetperms` | Server console: reset every permission rule |

Every command name can be changed on the panel.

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
- `server/custom.lua`: hooks (`CanAssign`, `CanAdjust`, `CanUseTicket`, `TaskCredit`, `OnServiceStarted`, `OnServiceEnded`)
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
