# Changelog

## [1.10.1] - 2026-12-21

### Changed
- The pieces to collect get a 3D text instead of a GTA marker. Requires bxnde-bridge 0.29.0 or newer.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/service.lua`
- `locales/en.json`, `locales/hu.json`
- `web/*`

## [1.10.0] - 2026-12-20

### Added
- "Buy premium points" button in the shop when it takes premium points. It opens the points page of `bxnde-premium-shop` (2.4.0 or newer).

### Fixed
- Grass and leaves no longer float: they stand on the ground and lean with the slope.
- Pieces are only placed when the ground is loaded.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `client/modules/nui.lua`, `client/modules/site.lua`
- `locales/*.json`
- `web/*`

## [1.9.0] - 2026-12-20

### Added
- The shop can take premium points. Set Payment to "Premium points" on the Shop page. Needs `bxnde-premium-shop`.
- If the item can not be given, the points go back to the player.

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/modules/settings.lua`, `server/modules/shop.lua`
- `shared/defaults.lua`
- `types/punishment.lua`
- `web/*`

## [1.8.1] - 2026-12-19

### Changed
- Up to 20 Discord webhooks can be added (it was 10).

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `server/modules/settings.lua`
- `web/*`

## [1.8.0] - 2026-12-18

### Added
- Discord names next to the in-game names: players and staff members in the history, the assign list, the community services in progress, the overview and the Discord logs. Players can be searched by Discord name too. Needs bxnde-bridge 0.22.0 or newer (without it the names are simply not shown).
- New column `license` in `bxnde_punishment_log` (added automatically).

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/admin.lua`
- `server/modules/database.lua`
- `server/modules/sentences.lua`
- `server/modules/webhooks.lua`
- `web/*`

## [1.7.0] - 2026-12-18

### Added
- History page in the panel: every entry of every player (assignments, changes, releases, tasks, quiz, tickets, escapes) with the staff member who did it, the change, the remaining tasks and the time. Search, filters (event, staff member, time) and pages.
- Several offenses in one assignment: their amounts add up (each with its own 1st / 2nd / 3rd offense) and the sum is cut to the maximum; all of them are written into the reason.
- New column `actor_license` in `bxnde_punishment_log` (added automatically): the license of the staff member, for statistics.

### Fixed
- The big panel stayed open when a staff member gave community service to themself.
- Only the service broom was taken when the service ended: every tool of the tool list (also the ones bought in the shop, e.g. the golden broom) is taken now.

### Files
- `CHANGELOG.md`
- `client/modules/nui.lua`
- `client/modules/service.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`
- `server/modules/admin.lua`
- `server/modules/database.lua`
- `server/modules/items.lua`
- `server/modules/sentences.lua`
- `shared/defaults.lua`
- `web/*`

## [1.6.0] - 2026-12-18

### Added
- Sanction table: the panel can give community service by offense. The staff member picks an offense and the amount comes from a sanction table downloaded from a URL (1st, 2nd or 3rd offense, counted from the earlier assignments of the same offense). The maximum per assignment, the job limits and the total maximum still apply. Settings: Values → Sanction table (URL, refresh time, table only, offense count from history). Format in the README.
- The offense and its count are written into the reason; a comment can be added.
- New column `sanction` in `bxnde_punishment_log` (added automatically).

### Changed
- With "Table only" on, the panel has no typed amount and the quick command gives nothing.

### Files
- `CHANGELOG.md`
- `client/modules/nui.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`
- `server/modules/admin.lua`
- `server/modules/database.lua`
- `server/modules/sanctions.lua` (new)
- `server/modules/sentences.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/punishment.lua`
- `web/*`

## [1.5.1] - 2026-12-18

### Changed
- The security layer is now the shared one of every bxnde script (`server/security.lua`); the Discord log and the penalty tasks of violations stay. New client helper `Callbacks.Emit` for guarded server events.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/modules/webhooks.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [1.5.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, one-time task tokens, server measured task time and distance, tasks-per-minute limit, shop distance check. Violations go to the console and a new "security" Discord category, and can kick the player or add penalty tasks.
- Server hook `OnSecurityViolation`.

### Changed
- Every piece of litter, leaves or weeds is 1 task now. The pieces are spread over the whole zone (not in groups); a new piece appears somewhere else for every one done. Settings: pieces at once, spread.
- Only one blip: the nearest piece (blue, green when you are there). The zone blip is off by default.
- The HUD has the bxnde look now (big remaining count, progress, done / total / pieces, next piece, tool).
- Shop prices are much higher by default.
- No bin bag in the hand when picking up litter.

### Fixed
- The shop NPC stands on the ground and comes back when the game removes it.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `server/security.lua`
- `server/custom.lua`
- `server/modules/admin.lua`
- `server/modules/sentences.lua`
- `server/modules/settings.lua`
- `server/modules/shop.lua`
- `server/modules/webhooks.lua`
- `client/modules/nui.lua`
- `client/modules/service.lua`
- `client/modules/shop.lua`
- `client/modules/site.lua`
- `client/modules/work.lua`
- `locales/*.json`
- `web/*`

## [1.4.1] - 2026-12-18

### Fixed
- Client error at start (`Site` was used before it was loaded), so the community service did not start on the client.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/service.lua`

## [1.4.0] - 2026-12-18

### Added
- Shop NPC in the area: brooms, tickets or any other item for cash or bank money. The window shows the item pictures and what each item does. Price, money and inventory space are checked by the server. New settings page: Shop (ped model, position, blip, payment, only for serving players, items and prices).
- Guide window when a player gets community service: where to go, how to work, the area penalty, the quiz and the shop. Shown once per sentence, can be switched off.
- Realistic tasks: litter, leaves or weeds are placed around the spot and every piece has to be picked up, swept or pulled out one by one. Can be switched off (one timed task per spot as before).
- 25 new default quiz questions (40 in all) in Hungarian and English.
- Server hook `OnShopBuy`.

### Changed
- Quiz questions come more often: every 60-90 seconds by default. Servers that still had the 15 default questions and the old timing get the new ones once.
- The area, the spot blip and the marker are blue now (green at the right place).

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `shared/defaults.lua`
- `types/punishment.lua`
- `client/modules/nui.lua`
- `client/modules/service.lua`
- `client/modules/shop.lua`
- `client/modules/site.lua`
- `server/custom.lua`
- `server/data/quiz.lua`
- `server/modules/sentences.lua`
- `server/modules/settings.lua`
- `server/modules/shop.lua`
- `locales/*.json`
- `web/*`

## [1.3.2] - 2026-12-18

### Fixed
- When no task spot is inside the area, no spot is given at all (before, the spots outside the area were still used).
- Players already serving get a new spot within a few seconds when the spots or the area change in the settings.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/modules/sentences.lua`

## [1.3.1] - 2026-12-18

### Fixed
- Task spots outside the area are no longer given to players. Before, a spot outside the area showed a blip where the player could not work, and walking there counted as leaving the area.
- The settings show a warning and mark every spot that is outside the area. The server console warns when no spot is inside the area.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/modules/sentences.lua`
- `locales/*.json`
- `web/*`

## [1.3.0] - 2026-12-18

### Added
- Item pictures from the inventory in the item pickers of the settings and next to the tools and tickets in the panel. Long names stay on one line and end with "...".
- Service broom: every player on community service gets a plain broom (`service_broom`) when the service starts and loses it when it ends. Only a broom with the community service metadata (`punishment = true`) works and is taken back; a broom bought in a shop does not count.
- Rules quiz: every 2-3 minutes (editable) the player gets a question about the server rules. A right answer takes 10 % (editable) of the remaining tasks off, a wrong answer does nothing. Questions, answers, timing and reward are edited on the new Quiz page; the first start adds 15 default questions in the server language. New Discord category `quiz`.
- The next spot is easier to find: a blip on the map and minimap, a sound and a green marker / blip / HUD row when you stand at the right place.
- When qs-textui, bxnde-interface or sleepless_interact runs (bridge `interact`), the spot shows its 3D prompt instead of the marker.
- Item images in `install/`.
- All 15 languages are complete.

### Changed
- Item names are English now: `service_broom_1`, `service_broom_2`, `service_broom_3`, `golden_broom`, `service_ticket`, `service_ticket_small`. Saved settings are converted once.
- The HUD on the right is smaller and cleaner; the distance counter is gone.

### Fixed
- After a resource restart, a reconnect or a character switch the player on community service got back the HUD, the area check and the restrictions only sometimes (and could walk away). The server now sends the full state again until the client confirms it. Leaving the area in the first seconds after joining only teleports back, without a penalty.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `client/modules/service.lua`
- `install/*.png` (new)
- `locales/*.json`
- `server/data/quiz.lua` (new)
- `server/modules/admin.lua`
- `server/modules/items.lua`
- `server/modules/sentences.lua`
- `server/modules/settings.lua`
- `server/modules/webhooks.lua`
- `shared/defaults.lua`
- `types/punishment.lua`
- `web/*`

## [1.1.0] - 2026-12-17

### Added
- Permission per action: settings, panel, quick assign, assign, offline assign, increase, decrease, release, log and acting on themselves. Every rule takes ACE permissions, framework groups and jobs (`police` or `police:2` = grade 2 and up).
- Quick assign from the chat: `/kozi [id] [amount] [reason]`. The command name can be changed and the command can be switched off on the General page.
- Several Discord webhooks, each with its own name, colour, on/off switch, test button and categories (assign, quick assign, adjust, release, complete, ticket, escape, task, settings saved).
- Assignment limit per job.
- New server exports: `Can`, `GetRights`.
- Chat hint for the quick assign command.

### Changed
- Old settings are converted on start: the admin rule goes to every action, the job flags to the matching actions, the single webhook becomes the first entry of the list.
- The log and the player history are only shown with the log permission.
- README and changelog are in English.

### Fixed
- Closing the settings opened from the community service panel left the panel on the screen without a working mouse cursor.

### Files
- `CHANGELOG.md`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `README.md`
- `server/modules/admin.lua`
- `server/modules/api.lua`
- `server/modules/sentences.lua`
- `server/modules/settings.lua`
- `server/modules/webhooks.lua`
- `shared/defaults.lua`
- `types/punishment.lua`
- `web/*`

## [1.0.0] - 2026-12-17

### Added
- First release: community service only.
- Assign, +/- adjustment (negative values too), release, history, Discord log.
- Task spots in a zone, escape penalty, restrictions.
- Tool items (faster, multiplier, chance of one more) and ticket items (negative or positive value).
- Settings panel: permissions, values, zone, tasks, items, restrictions, appearance, integrations.
