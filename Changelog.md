# 🛠️ Version v2.3.0 (Current)

This release lets players sign up for minister slots themselves, gives each Discord server its own minister schedule, and brings alliance rosters, troop tiers and a Transfer Cap to Player Sync. Thanks to @mwallace72 for Slot Reminders, Fill Day, per-server minister schedules, List Display with local times, Discord links for members, choosing the minister days, minister list fixes and more.

* 🙋 **Players sign up for minister slots themselves** - each day post gets a **Sign up** button (first come, first served) or an **Apply** button, where players send the hours they're online and leaders hand out the slots. A first-time player enters their ID and alliance tag once, and a returning player books without a pop-up. A new setup starts on first come, first served. An install that already had minister channels starts on **Off**, so leader-only booking carries on until you switch. See [Minister Scheduling](Minister-Scheduling)
* 🛡️ **Leaders' Panel** - leaders review applications, let the bot suggest a schedule from them, edit and lock slots, then **Publish**. **Start New Cycle** saves the week to the Event Archive and clears it, and **Auto-Cycle** can do that by itself. A **Leader Role** lets members who aren't bot admins use the panel
* 📄 **Fill Day and Google Sheet import** - **Fill Day** replaces a whole day with a pasted list of player IDs in slot order. **Sheet Settings** links a Google Form response sheet and imports new answers as sign-ups, and rows the bot can't read are listed under **Sheet Problems** with the reason
* 🗓️ **Choose the minister days** - leaders pick which prep day each of the three schedules falls on, and the day post and the sign-up closing time follow that choice
* 🔔 **Slot Reminders** - under Minister Settings, admins add times in minutes before a slot, and players with a linked Discord account get a private message with their slot in their own local time. Reminders start off. Players can stop or resume them from the message, the member list and day post show who has them off, and a closed inbox is noted in the minister log
* 🏠 **Each server has its own minister schedule** - settings, channels, bookings and reminders are kept per Discord server, so several servers can run Minister Scheduling side by side. Your existing schedule stays with the server it was set up in, and **Delete Server ID** is no longer needed
* 🧾 **List Display and local times** - Minister Settings → **List Display** shows or hides the alliance, puts the alliance or name in a grey box, and can add each reader's local time after the UTC time on day posts. `/minister_list` follows the same settings. A long day continues in a further message instead of losing slots, and names with backticks or line breaks no longer break the list
* 🔗 **Link a Discord user to a member** - Manage Members can link, change or remove a member's Discord account and filter by Discord user ID, and member imports and exports carry a Discord User ID column. Slot Reminders and Move Discord Link in Edit Slots use this link
* 👥 **Player Sync reads whole alliance rosters** - if your API returns a whole alliance in one request, set it up under Player Sync → **Roster** and give each alliance its tag. Each sync checks the roster first and looks up only the members who are missing from it, which cuts the number of requests sent to the API. See [Player Sync](Player-Sync)
* ⚔️ **Troop tiers** - Player Sync can sync Infantry, Cavalry and Archer tiers, and `/w` shows them under Troops. Rosters don't include troop tiers, so once a week the sync looks up every member on their own to fetch them
* ⏳ **Players the API is still looking up** - when the API says it's still fetching a player's data, the bot asks again at the end of the sync instead of marking that player as failed
* 🚚 **Transfer Cap** - when the API confirms that members have transferred, Auto-remove Transfers now removes all of them, however many there are. To limit that, set a **Transfer Cap** under Member Kingdoms, which is off by default. Transfers the API hasn't confirmed still use the safety check, which removes nobody when more than 20% of the alliance would go
* 📋 **Clearer Sync Log** - results are grouped under transfers, level, name and kingdom changes, power changes are counted, and members the API has no data for get their own list. The new **Keep** setting decides which results stay in the channel: all of them, only those with changes, or none. The Player Sync hub shows which fields are set, and **Test** shows the full picture link
* 📅 **Cesares Fury spelled right** - notifications use the correct name, and reminders you already created are renamed once on the next start
* 🐛 **Fixes** - Attendance History no longer lists players in legion sessions they were never marked in, hand-marked Swordland Showdown and Tri-Alliance Clash sessions show in the summary and count toward No-Shows, No-Shows counts a player once per event day across both legions, and gift code deletes the API refused are no longer retried

# 🛠️ Version v2.2.0

This release adds Player Sync, which keeps your members' names, Town Center levels, kingdoms, power and pictures up to date from a player-data API you connect. It also reworks Member Kingdoms around a kingdom scan that picks up where it left off, lets you see and stop the bot's background jobs, and brings a large round of fixes to permissions, themes, notification timing and gift codes.

* 🔄 **Player Sync keeps your roster up to date** - under Alliances → Player Sync, a Global Admin connects any player-data API that answers a player ID with JSON, and the bot syncs names, Town Center levels, kingdoms, power and pictures from it. You set the connection, your API key and where each value sits in the API's answer, check the setup with **Test** on one player, then turn on **Auto Sync** (daily by default, anywhere from 1 to 720 hours) or run **Sync Now** and **Sync Alliance** yourself. Changes are recorded in Alliance History, a member whose kingdom changed is caught up on the gift codes they're owed, and members the API doesn't know are left as they are. Player Sync stays off until a Global Admin sets it up. See [Player Sync](Player-Sync)
* 📋 **A Sync Log channel per alliance** - each run posts its live progress and results to the alliance's Sync Log channel, set under Player Sync → Channels or in the alliance's Channel Setup. Results are removed after 5 minutes by default, which you can change or switch off
* 🔗 **The rest of the bot uses your API too** - once Player Sync is set up, new members are looked up as they're added (ID channel, `/register`, Add Members and screenshot reviews), the kingdom scan asks the API first, and Auto-remove Transfers only removes a member when the API confirms they moved. Every lookup shares one request budget and keeps to the per-minute and daily limits you set, and a gift code redemption always goes first
* 👤 **`/w` shows more** - level, power, picture and when the player was last synced, and admins can look up IDs live through Player Sync. Minister logs show player pictures too
* 🗺️ **Member Kingdoms reworked** - the menu is now **Members to Fix**, **Alliance Kingdoms** and **Kingdom Scan**. The scan tries the likely kingdoms first, then a kingdom range you set, saves each kingdom the moment it's found, and picks up where it left off after a pause, restart or failed run. **Auto-scan**, off by default, checks one member at a time while the bot has nothing else to do, and members it can't find are tried again after 30 days
* ⏹️ **See and stop background jobs** - Bot Health → Running Now lists what the bot is working on or has waiting (gift code redemptions, member adds, kingdom scans, Player Sync runs) and lets you stop a job, with Clear Queue moved inside it. The dashboard also counts the errors logged in the last 24 hours
* ⏳ **Menu timeouts you control** - Bot Health → Settings adds **Menu timeout** (default 120 minutes) and **Confirm dialog timeout** (default 60 seconds), and every menu and confirmation follows them. A timed-out menu still responds, and clicking an old `/settings` menu reopens the main menu
* 📝 **Choose who can fix a screenshot review** - a per-alliance **Editors** setting decides who may fix a Bear Tracking hunt or attendance upload before it's saved: the uploader only (default), the uploader and that alliance's admins, or anyone
* 🚪 **Leave a Server** - Maintenance → Leave a Server lists every Discord server the bot is in, with its member count and how many of your alliances are linked to it, and lets the bot owner make the bot leave one
* 🔐 **Permissions are checked on every click** - menus re-check the permissions of whoever clicks, and admins granted through a Discord role are no longer refused on their first click
* 🎨 **Server themes stay in their own server** - a theme set for one server only applies there, and the default theme stays bot-wide
* 🔔 **Notification times are right** - times labeled UTC are stored as UTC, offsets like `UTC+5:30` work, Bear Trap and Viking Vengeance schedule their next occurrence correctly, and weekday repeats include today and keep the right hour across daylight saving changes
* 🎁 **Gift code fixes** - codes wrapped in markdown such as backticks are detected correctly, and existing ones are cleaned up once at startup. Connection errors and server errors are retried instead of failing members on the first attempt, and "no kingdom on file" and connection errors show a clear reason. Periodic validation uses your test ID again, falls back to a member with a kingdom when the test ID has none and checks the codes still being validated first. The default test ID is now `47576897` (kingdom 259), and installs still on the old default move to it automatically. The alliance picker shows every alliance past 23 with the All alliances options on every page
* 🐛 **Fixes and reliability** - a Discord outage at startup no longer deletes gift channel, ID channel or OCR resume data, a batch of "interaction failed" errors is gone (including Check for Updates when already up to date), a failed member add or `/register` no longer leaves the database locked and duplicate pasted IDs are dropped, transfers respect the alliance kingdom lock, a job the bot can't run no longer holds up the queue, lists stay within Discord's 25-option limit, button rows no longer wrap a single button onto its own line, Bear settings save for alliances that had none yet, attendance date and legion edits, sort preferences and member-add resume data save correctly, Restart works in place on Linux and in containers, the member list sorts and counts by TC and Kingdom, the kingdom scan is faster, and menu text throughout reads plainer

# 🛠️ Version v2.1.3

This release brings admin permissions to Discord roles, adds a one-time import for communities moving over from the JS bot, gives Power and Combat Power proper manual editing, and rounds out Bear Tracking, Attendance and notifications with the fixes that piled up since v2.1.2.

* 🛡️ **Admin tiers can be granted to a Discord role** - under Settings → Permissions you can now hand any tier except Bot Owner to a role, and every member holding that role inherits it. A member who also has a personal grant keeps whichever tier is broader, with both alliance assignments combined, and role grants now apply everywhere including Minister Scheduling, Member Management and screenshot uploads
* 💾 **Import from the JS bot** - Backup System → Import from JS Bot brings alliances, members, admins, gift codes with each member's redemption history, ID channels, change history and test IDs across from the JS bot's `Database.db`. Point it at a file on the server or upload one in Discord; the bot backs up its own data first, existing data always wins, and running the same import twice adds nothing
* 📊 **Power and Combat Power can be set by hand** - fill them in per member through Edit, in Bulk Edit lines, or from the Power and Combat Power columns of a spreadsheet import. Manual values are recorded in the same history as screenshot readings, so Power Changes and the ranking badges treat them alike
* 🐻 **Up to four bear trap slots, plus a linked farm alliance** - alliances running extra trap times are no longer limited to Trap 1 and Trap 2; slots are picked up from the screenshots themselves with nothing to configure. A main alliance can also link a farm alliance, so farm-time damage rolls up into the main alliance without keeping a separate roster
* ✏️ **Attendance records can be edited after saving** - session reports now carry an Edit button that reopens everything the screenshots produced, including Tri-Alliance Clash battle stats and the per-stat MVPs, and reopening a stored record no longer disturbs the matches already saved
* 🔔 **Every event phase has its own notification** - KvK phases and Tri-Alliance Clash legions each carry their own template, default wording, schedule board label and repeat, so a board shows "KvK - Borders Open" rather than three lines all reading "KvK". Editing a phase's description is now what actually gets posted when it fires
* ♾️ **Eternity's Reach runs every 2 weeks** - it shipped as a 4-weekly event, so reminders skipped every other occurrence. Reminders you already created are corrected automatically the first time the bot starts
* 👤 **New players added from a review get a real name** - typing an unknown player ID into a Bear Tracking or Attendance review used to add them as `Player 12345678`. The form now has a name field, pre-filled with the name the screenshot showed, so they join under their real name; leave it blank and the placeholder is still used
* 🔤 **Short names are read again** - Bear Tracking threw away any screenshot name with fewer than three letters, which meant a name like `6m3` never matched a member and had to be fixed by hand after every hunt
* 🌍 **Arabic names render correctly in charts** - names came out reversed on newer chart libraries, so fresh installs saw every Arabic name backwards in Bear damage charts and attendance reports
* 🚦 **Redemption follows the gift API's rate limit** - the API publishes how many redemptions a minute it will take, and the bot now reads that and waits for the budget to refill instead of ignoring it. If the API does turn one away, everything pauses until it says to resume, rather than only the member who was turned away. This matters most on shared or panel hosting, where several bots share one address and therefore one budget
* 🎁 **Auto-remove Transfers can no longer empty an alliance** - if a redemption run reports more than a fifth of an alliance as being out of kingdom, nobody is removed and those members are flagged as wrong kingdom for you to check instead, so one bad API run can't clear a roster
* 🆔 **ID channels explain themselves** - an ID channel can post and pin a message telling members exactly how to enter their data there, with separate toggles for posting and pinning
* 🐛 **Fixes and reliability** - redeeming a gift code by player ID no longer refuses with a permission error, a member with no name no longer breaks the summary at the end of a redemption run, database connections no longer leak in the background loops that caused intermittent "unable to open database file" errors, a database read failure during redemption is reported as its own error rather than "no kingdom on file", the health dashboard opens faster, attendance event lists page past 25 events, low-memory hosts now release one OCR engine before loading the next, and an audit batch fixed minister scheduling, alliance history, settings and member list bugs

# 🛠️ Version v2.1.2

A quick patch fixing alliance creation and deletion on new bot installs, plus a few improvements to member registration and unblocking setup on limited hosts that don't have capacity to run RapidOCR for Bear Track / Attendance features.

Note that we have a freely accessible external OCR Service hosted at https://ocr.whiteout-bot.com that you can use if your hosting provider cannot accommodate local OCR.

* 🛡️ **Creating and deleting an alliance works again on a new install** - creating an alliance failed with "table alliancesettings has no column named start_time", and the delete flow still referenced an invalid-ID tracking table that no longer exists, so it errored out before removing anything
* 📦 **OCR is now optional at install time** - if onnxruntime or RapidOCR can't be built (common on low-memory hosts), the bot boots anyway with screenshot reading switched off and tells you so. Point it at an External OCR Service to turn it back on
* 🆔 **Players can register their own name and level** - both `/register` and the ID Channel now accept a name and furnace level alongside the ID, so new members don't enter the roster as `Player 12345678`
* 💬 **Clearer ID Channel guidance** - the channel setup screen and the reply to an unreadable post now show the exact format for that alliance, depending on whether it spans one kingdom or several
* 🔐 **Member Kingdoms is now Global Admin only** - its buttons act on every alliance, so it's no longer reachable by server or alliance admins

# 🛠️ Version v2.1.1

This release finishes the move to the new gift-code system: kingdom detection is out of the redemption path, members whose kingdom the game rejects are collected for you to fix, and the last remnants of alliance sync are gone.

As flagged in v2.1.0, player names and Town Center levels can no longer be fetched automatically. Rather than retire the features that depend on them, this release adds proper manual editing - so names, levels and kingdoms are yours to maintain, and alliance history keeps recording those changes.

* 🗺️ **Kingdom detection moved out of redemption** - redemption no longer stalls hunting for a missing kingdom; detection is now a background scan under Alliance Management → Member Kingdoms that yields to any incoming gift code, scans several members at once, reports progress in the embed and to the Alliance Log channel, and resumes where it left off after a restart
* 🩹 **Wrong kingdoms are collected, not skipped** - members the game rejects during redemption land on a Wrong Kingdoms screen where you can set their real kingdom individually or fix a whole transferred group at once; fixing a kingdom automatically redeems the still-valid codes they missed
* 🔁 **Auto-remove Transfers** - the old sync-based removal is back as a per-alliance toggle: when a redemption shows a member has left the alliance's kingdom, they're removed and logged. Off by default, and already on for any alliance that had auto-removal enabled before
* ✏️ **Manual member editing** - rename players and set Town Center levels and kingdoms by hand, individually or in bulk, with every change recorded in alliance history. Member lists show how many members are still unnamed and can filter down to just those, and imports accept name, level and kingdom columns so a whole roster can be filled in from a spreadsheet
* 🆔 **Kingdom on signup** - the ID Channel and the Register command both accept a kingdom alongside the ID for multistate alliances, so those members arrive with the right kingdom instead of waiting on detection
* 👤 **Minister names set manually** - the API name refresh is gone, replaced by a manual entry screen under Minister settings
* 🔄 **Alliance sync fully retired** - the sync cog, the old player API client, and the per-alliance Settings panel (sync interval, start time, sync channel messages) have all been removed, along with the remaining buttons that pointed at them
* 🖼️ **Attendance and Bear OCR** - typing an unknown ID during review no longer tries a dead name lookup; the ID is confirmed against the alliance's kingdom and added under a placeholder name for you to rename
* 🧵 **Queue reliability** - fixed simultaneous OCR and gift redemption wedging the process queue, and a stuck handler is now abandoned instead of blocking everything behind it
* 📦 **Install fixes** - setuptools is required again (unpinned) to fix requirement installs during upgrades on some hosts, the build toolchain is protected from removal, and a failed install now prints the last ~15 lines of pip output for troubleshooting

# 🛠️ Version v2.1.0

This release keeps gift code redemption working after the gift-code redemption system changed, adds a new Member Kingdoms toolkit for the member state each redemption now requires, and rolls in the fixes that were pending.

Due to the changes to the gift redemption site, which no longer allows us to automatically update player names, town center levels and kingdom, some features (such as alliance history) will likely be retired in a future release, or will need to be sourced elsewhere (eg. manually).

* 🎁 **Redemption rebuilt for the new gift-code system** - the Gift Redemption API now requires each member's kingdom and dropped the captcha, so redemption was rebuilt around it; the captcha step is gone entirely and most members keep redeeming with no setup
* 🗺️ **New Member Kingdoms tools** - a one-time cleanup under Alliance Management → Member Kingdoms that fills in every member's kingdom at the press of a button: Auto-bind alliances by their members' majority, Assign the alliance's kingdom to members missing one, and Resolve the stragglers with a no-reward probe
* 🔓 **Home kingdom and Kingdom Lock are now separate** - Set Kingdom on an alliance just sets its home kingdom (used for redemption, never rejects anyone); a new Kingdom Lock toggle is the only thing that restricts who can be added, and only when you switch it on
* 🔁 **Automatic transfer fix** - when a member moves to a new kingdom, redemption now detects it, corrects their kingdom on the fly and retries, so a kingdom transfer no longer means a failed reward
* 🔄 **Alliance sync retired** - the player-info service that sync relied on was removed, so automatic nickname, level and roster refresh is no longer possible; member kingdoms are managed through Member Kingdoms instead
* 🧵 **Redemption reliability** - alliance-wide redemption now runs even when no channel is configured (previously it failed silently and only the validation member got the code), redemptions resume properly after a restart, and rate-limited members no longer block the rest of the queue
* 📋 **No-Shows tracking** - Attendance has a new No-Shows view that ranks each alliance's repeat absentees for Swordland Showdown and Tri-Alliance Clash, showing no-shows, attended and excused counts with a turnout rate, filterable by event and by a 30-day, 90-day or all-time window; excused absences never count against a member
* 📢 **New Redemption Channel setting** - Alliance Settings now has a dedicated channel for redemption logs, split off from the Sync Channel; existing alliances are migrated automatically
* 🐛 **Bug fixes** - gift code channel scanning, Set Kingdom modal interaction failures, duplicate/missing notifications in non-UTC timezones, minister rebooking, Bear views and OCR, attendance OCR sessions, safer database backups, and container memory detection, plus regression tests for all of the above

# 🛠️ Version v2.0.3

This release adds Power history, brings Bear Trap into Attendance, and delivers a batch of OCR, gift code, and self-hosting improvements and fixes.

### 🐻 Bear Tracking

* Bear hunts are now logged as Attendance events. Every bear submit creates or updates a matching "Bear Trap" attendance event automatically, so bear participation shows up in Attendance history, reports, and points alongside your other events. Edit or delete the hunt and its attendance event follows along.
* Optional hunt time - set a time (UTC) on a bear hunt from the Edit Hunt screen, or leave it blank as before.
* Now reads the in-game Damage Ranking reward pages, not just the result mail, so you can capture everyone's damage. Post the mail screenshot(s) plus a few ranking pages together for complete hunt data.
* Much better reading of non-English names (Cyrillic, Chinese, Japanese, Korean and more) by lining up the number and name columns from separate reading passes, so decorated and non-Latin names land more often on the right member instead of going unmatched.

### 📸 Attendance

* The same non-Latin name improvement applies to Attendance screenshot reading.
* Event reports now show friendly event names (e.g. "Bear Trap", "Tri-Alliance Clash") instead of internal keys like `[bear]`
* The internal Session ID was removed from the report and exports to reduce clutter.

### 💪 Power & Combat Power

* New Power and Combat Power history tracking - see how a member's power and combat power have changed over time, with per-type history views.

### 🎁 Gift Codes

* New Redeem History and a configurable per-alliance Redemption Summary. After each redemption run, the bot can post a per-alliance summary to your gift code channel (up to three silent messages) so everyone can see how it went
* Turn it on under /settings -> Gift Codes -> Settings -> Redemption Summary and pick which results to include (redeemed, already redeemed, and/or failed), with failures grouped by reason and ID.
* New Redemption History screen (under /settings -> Gift Codes) is a paginated, admin-only view of which accounts redeemed, already redeemed, or failed each code.
* Channel History Scan now auto-redeems and shares any valid codes it finds.
* Renamed the confusing "Pending" status to "Validating".
* Reworked the periodic check to lock per-code and yield to new codes to fix codes getting stuck in Pending state.
* Fixed codes discovered in your gift code channel not being shared with the distribution API.
* Fixed reactivated (previously-invalidated) codes not redeeming properly.

### 🤝 Alliance

* Per-alliance Kingdom lock - tie an alliance to its Kingdom so members from the wrong Kingdom are prevented from being added or registered for the alliance.

### 🔔 Notifications

* Fixed a crash when editing a notification embed that had an empty title or author.
* Added logging when a notification channel is missing or the bot lacks send permission, instead of failing silently.
* Added a missing database migration for auto-disabled notifications.

### 🩺 Reliability & self-hosting

* External OCR service (new) - you can now offload screenshot reading to an external OCR service instead of running the image-reading models on the bot host, which is a big help on small or low-memory machines. Set a URL under Maintenance -> External OCR (or the OCR_REMOTE_URL env var), or use the free shared service that's pre-filled as a suggestion; leave it blank to keep reading locally as before. Applies to both Bear and Attendance OCR.
* You can now restart the bot from the Bot Health menu even while work (redemption, OCR, etc.) is in progress.
* Bot Health now reports disk and memory against the container's quota (via cgroup) rather than the host machine.
* Update system fixes - beta builds no longer flag the older stable release as an update.
* The bot won't roll back to older code when one source is out of date.
* Backups are checkpointed and built off the main loop, run once per cycle, and startup/orphan scans no longer repeat on every reconnect - lighter and snappier overall.
* Fixed bulk member Remove and Transfer not posting to the activity log channel.
* Large dead-code cleanup and general hardening across the alliance, gift, notification, minister, attendance, and bot cogs.

# 🛠️ Version v2.0.2

This patch fixes a few priority issues that cropped up after v2.0.1, mostly around running OCR on 512MB memory hosts, with contributions from @leoallday 

* 🧠 **Low-memory OCR mode** — auto-detects small (512 MB) hosts and processes screenshots one language at a time, so multi-language uploads no longer drive the bot out of memory
* 💾 **Crash-resume for uploads** — if the bot restarts mid-upload it recovers the screenshots already parsed instead of making you start over
* ⏳ **OCR progress indicator** — a live progress and OCR status bar for attendance and a note to be patient during low-memory mode
* 🤝 **Alliance management fixes** — full debugging pass done on alliance-related cogs to patch numerous minor issues proactively
* 🎁 **Faster gift code retries** — codes that can't be confirmed on the first try (usually temporary API hiccups) are now re-tested within minutes instead of waiting for the periodic check
* 🐛 Stability fixes for heavy OCR on limited hosts (helps keep Discord connected, tidier memory cleanup)

# 🛠️ Version v2.0.1

### 📸 Attendance

* Players who score 0 points in Swordland Showdown and Tri-Alliance Clash are now automatically marked Absent, and you can mark players absent manually too.
* New CSV member import for adding lots of members at once.
* You can now delete an attendance event uploaded by mistake.
* Much better screenshot reading: improved handling of non-English names (Arabic, etc.), names mixed with numbers, and players shown without a score.
* Smarter duplicate-name matching so same-named players land on the right person.
* Fixed combat power being overwritten with event points.
* Fewer pop-ups while reviewing; they now appear only when you actually change a player match.

### 🐻 Bear Tracking

* Fixed row editing not picking up the ID you typed.
* Adding an ID now confirms the player it matched.
* Added a note that bear mails only list the top ~10 players by damage.

### 🩺 Reliability & self-hosting

* Fixed OCR not working properly on headless (cloud/VPS) servers.
* Fixed high CPU usage and crashes on low-memory VPS hosts.
* Fixed installs failing with "no space left" on some VPS hosts even when disk was actually free.
* Snappier menus and general performance improvements, plus automatic cleanup of leftover update files.

# 🛠️ Version v2.0.0 (included in v2.0.1 Release)

### 📋 TL;DR

* 🏠 **Main Menu refactor** — the old "Settings" menu is now a unified Main Menu across the whole bot
* 📸 **Attendance OCR** — upload in-game event mail screenshots and the bot logs who showed up along with their scores
* 🐻 **Bear Hunt damage tracking** — record total and individual damage by uploading screenshots
* 💪 **Power & Combat Power tracking** — pulled from attendance screenshots, including per-alliance power rankings
* 🩺 **Bot Health dashboard** — API/DB status, system info, cleanup tools, bot and cog restart
* 🤝 **Alliance Hub overhaul** — Alliances menu rebuilt for a cleaner flow with fewer clicks
* 🔐 **Permissions overhaul** — clearer tier-based access with support for multiple global admins
* 🎁 **Gift Code refactor** — split into focused parts, queue system, kinder to limited-resource hosts
* 🌐 **Proxy support** for gift redemption calls, so Tovarex gets rate-limited less
* 🎮 **Bot presence** — set the bot's Discord status/activity text yourself
* 🛡️ **Self-healing main.py** — it got tired of your missing cogs, so it now fixes itself for you
* 🛠️ **Better bot startup** — cleaner, clearer console output; only significant errors show up on the console
* ☕ **Bot Support & About** — one-click log gathering for tickets and a link to support caffeinated developers
* 🐛 Many 'bug fixes' (aka feature improvements) and much-improved stability

### 🏠 Main Menu Refactor

* The old "Settings" menu is replaced by a unified Main Menu.
* Cleaner routing and navigation across the bot and less clicking for the button you need.
* The "Other Features" button is gone with its options moved where they actually belong.

### 📸 Attendance OCR (New)

Stop tracking attendance manually. Upload the in-game event registration and result mail screenshots for Foundry and Canyon Clash and more, validate and adjust briefly if needed, then save the results. Quick and efficient.

* Reads your screenshots — supports Foundry Battle, Canyon Clash, Alliance Showdown, and Power Rankings mails. The bot pulls out the player names and numbers, matches them to your alliance roster, and shows you a quick review before saving.
* Smart name matching — handles fancy/decorated nicknames and a wide variety of alphabets, learns from any corrections you make, and can fall back to matching by any player ID you specify.
* A review-and-fix step — nothing is saved blindly. Check the matches, fix any issues, then submit. Saved events can be reopened and edited later as well.
* Attendance history per player — see who's been showing up over time.
* Reworked Attendance menu — now an alliance-scoped hub that ties session marking, history, and reports together.
* Updates each member's Power and Combat Power whenever you process Foundry and Canyon Clash event registration screenshots.
* Power shows up in the member list, a new Power Rankings view, the `/w` command and exports.
* Power Rankings screenshots are supported too if you want to update rankings more often than Foundry/Canyon registration would permit.

**Note:** Currently only supports English-language UI screenshots. Other languages will be included in the future.

### 🐻 Bear Hunt Damage Tracking (New)

* New Bear Track feature (idea and initial code by Destrimna) — records, views, and charts bear hunt damage per alliance.
* Upload bear hunt screenshots — the bot reads the damage numbers and maps them to your registered members.
* Smart name matching — just like attendance OCR, it handles fancy/decorated nicknames and a wide variety of alphabets, learns from any corrections you make, and can fall back to matching by any player ID you specify.
* Smart OCR engine handling — the bot checks which OCR models are needed based on your alliance's player names and uses only those needed to successfully handle your alliance's names.
* Re-run the read with a different OCR engine in case of any issues reading names.
* Per-player damage history with hour / day / month filters, plus hunt views and damage charts.
* Optional auto-delete of uploaded screenshots and a configurable review timeout.
* Yes, this feature will eventually be merged into Attendance.

**Note:** This feature already supports all in-game UI language screenshots.

### 🩺 Bot Health (New)

* A new Bot Health tracker with at-a-glance status for:
  * API connectivity
  * Database health
  * System info
* Restart controls — reload a single cog or the whole bot from the menu directly.
* Cleanup tools to clear out old files and keep the bot running well.
* Built so admins can self-diagnose without digging through logs directly.

### 🤝 Alliance Hub Overhaul

* The Alliances menus were rebuilt and unified for a cleaner flow with fewer clicks, including member tasks (transfers, removals, sync) which now live in one consistent alliance flow.
* Opening the Alliances menu leads to an alliance selection drop-down along with buttons for global actions.
* Selecting an alliance to manage opens the alliance-specific settings. Manage members, set up channels, modify settings, view member history and power rankings and more...
* Alliance-related cogs were unified under a consistent `alliance_*` naming scheme:
  * `id_channel` → `alliance_id_channel`
  * `w` → `alliance_w_command`
  * `logsystem` → `alliance_logs`
  * `control` → `alliance_sync`
* Confusing "Control" term renamed to "Sync", with options to auto-delete sync progress messages after completion and post the sync and change messages silently.

### 🔐 Permissions System Overhaul

* Rebuilt around a single, central permissions manager.
* Clearer tier-based access: Owner / Global / Server / Alliance.
* Multiple global admins are now supported, with quick and easy promotion.
* Buttons you can't use are now consistently grayed out instead of complaining when clicked.
* Standardized "you don't have permission" messaging everywhere.

### 🎁 Gift Code Refactor

* The one giant gift-code file was split into focused parts with redemption logic, settings, UI, and channel handling now separate; this makes it easier to maintain.
* The redemption flow was tuned so it doesn't overwhelm low-resource hosts.
* Entering a gift code manually now also queues it for auto-redemption.

### 🛠️ Better Bot Startup

* The console output at startup was completely reworked — clear phases, readable status, far less noise.
* Startup, the live console display, and restart handling were split out of `main.py` into their own tidy pieces.
* A big `main.py` cleanup — dead code trimmed and the startup steps made clearer.

### 🎮 More Features & Fixes

* Request Support can now bundle your logs into a single zip (sanitized of your sensitive bits), so you can drop it straight into a support thread with no further details and hope the underpaid developers will figure out what went wrong.
* Updated About Project with project info, contributor links, and a link for anyone who wants to show their love for Python bot development.
* When members self-register with `/register`, their Discord account gets tied to their in-game ID (shown in `/w` when available).
* Added a manager that loads/unloads the image-reading (OCR) models intelligently on demand.
* Implemented a central queue that runs heavy operations (gift redemption, member adds, OCR jobs) one at a time to avoid stepping over each other and overloading the bot.
* Notification features renamed from `bear_trap_*` to `notification_*` so they're event-agnostic.
* Set the bot's Discord status and activity text (e.g. "Playing Whiteout Survival") from the Maintenance menu.
* Added `HTTPS_PROXY` support so redemption calls can route through a proxy.
* Dropped in `main.py` with no `cogs/` folder? It now downloads the matching source and restarts itself, deploying itself in one step to avoid support headaches.
* Advanced: the source URL can be overridden with `BOT_BOOTSTRAP_URL` (handy for forks and testing).
* A new `tests` suite (pytest) guards against code regressions. Ships only to people cloning the repo with git (excluded from release downloads) and stays versioned alongside the code it tests.
* Quieter connection handling — the bot no longer spams "connection issue" messages on brief API blips; it only alerts when the API genuinely appears down.
* Automated testing (CI) jobs updated for the latest bot messaging changes.
* No more notification spam when the bot loses access to a channel or gets kicked.
* Bear Hunt & Attendance reviews no longer falsely "expire" — after you successfully submit (or cancel) a review, it stays put instead of getting overwritten with an "expired" notice hours later.
* Alliance deletion cleaned up — deleting an alliance now reliably removes its members, and any orphans are detected on startup with one-click cleanup (or reassignment).
* Upstream HTTP hiccups (403/429/502/503/504) treated as temporary, preventing wrongful "code invalid" marks.
* Friendlier error handling in a few menus and standardized verbosity (print and log errors, log everything else).
* `onnxruntime` engine for OCR and CAPTCHA moved over to the stable channel when running Python 3.14.
* Lots of dead-code removal and structural cleanup.

# 🛠️ Version v1.4.3 (included in v2.0.1 Release)
- Added support for custom time ranges in the member change tracking (name/furnace change history)
- Added option under Bot Operations > Control Settings to auto-delete Alliance Control messages (messages are still kept by default; enable on a per-alliance basis)
- Added session timeouts, closure and various other code enhancements in an attempt to fix the bot crashing during redemption
- Fixed the issues causing admins to be unable to view or edit Notifications

# 🛠️ Version v1.4.2 (included in v2.0.1 Release)
⚠️ Due to updated packages used by the bot, **this release requires Python 3.11+.** Please ensure you are using at least Python 3.11 before you update to this version of the bot, or you may encounter issues. ⚠️
- **New Themes ("Pimp My Bot") cogs** with contributions from @G0DeSs76 and @bahraini69 
    - Fully customize your bot with custom themes including dividers, colors and emoji customization.
    - Import and export themes; different themes can be applied on different servers
    - For details, please check: https://github.com/whiteout-project/bot/pull/76
- **Permission system refactor** - we now use a separate permission handler and fixed several issues.
    - A "server admin" with no alliances assigned will now have access to all alliances on the respective server
    - Assigning specific alliances to the server admin will restrict them to manage only those particular alliances
    - Buttons that shouldn't be accessible are now properly grayed out instead of providing errors
- Notifications - Fixed issues with the mention message not appearing with notifications
- Bot - Further improvements for Python 3.14+ support
- Bot - Improved detection when running in a container
- Many other minor fixes/changes

## 🛠️ v1.4.1 (Current)

Quick patch for Python 3.14+ support along with some important fixes.

- The event templates were updated with proper thumbnails for each event type
- Python 3.14+ compatibility with the latest packages
- Announcement channel support for Wizard, Schedule Boards & notification channel selection
- New `{tag}` variable for mentions with warning for improper `@tag` usage
- Option to reset notification event templates to default
- Invalid ID removal now requires 3 consecutive API errors to prevent false deletions
- Fixed custom template images & thumbnails not being used in Wizard
- Fixed Mercenary Prestige/Caesares Fury boss schedule (now repeats every 3 weeks)
- Fixed ID channel scanning wrong time window on startup & silenced exception reactions
- A few other minor bug fixes

## 🛠️ v1.4.0

### Bot Core
- Graceful shutdown with Ctrl+C handling implemented (no more confusing exit tracebacks)
- Member list Import/Export added (CSV & TSV support, incl. IDs and other parameters)
  - Exports are sent via DM with fallback to ephemeral in-channel
- “FID” removed from UI, now consistently labeled “ID”
- Bot Operations > Control Settings:
  - Toggle member removal on transfer
  - Optional notification on removal
- Documentation moved from README to Wiki
- Docker image has been set up and auto-builds via CI on release
- Various Docker deployment improvements and fixes (because Dom loves Docker 🐳)
- Python venv is now required to run the bot to avoid dependency issues (can bypass with `--no-venv`)

### Attendance
- Attendance marking has a new Multi-select UI (much faster to use)
- Added support for Legion selection to properly track past attendance
  - Edit attendance sessions manually and set to the correct Legion
- Added list sorting by:
  - Score
  - Name (All / Present-first / Absent-first)
  - Last Attendance
- New Sort Order settings menu
- Added “Post to Channel” for easy attendance report sharing
- Fixed Arabic name display in text-based reports
- Fixed report generation errors

### Alliance
- View Members list now shows ID and State
- Unified manual alliance control (single & multi-alliance)
- Added Multi-select UI for:
  - Member transfers
  - Member removals
- Added safety:
  - Auto-removal capped at 20% of alliance per run

### Minister Management
- Minister menu now shows channel configuration status with warnings
- Pagination added to time-slot selection
- Time Offset Mode added (:15 / :45 instead of :00 / :30)
- Proper handling for right-to-left Arabic names
- Channel list display modes:
  - Available only
  - Booked only
  - Both

### Minister Archive (New)
- New Minister Archive cog added to Minister menu
- Save full appointment lists & change logs to the database
- Option to clear all active appointments & logs on archive save
- Change logs now always saved to KvK database
- Added controls to:
  - View archives
  - Post archived lists to a channel
  - Delete archives on demand
- Archive features restricted to Global Admin

### Gift Code
- Added support for:
  - VIP-only codes
  - Minimum town center level codes
- Added handling for reactivated gift codes:
  - Reactivation clears previous redemption records
- Made the Gift Operations embed text more helpful for newer users
- Added some post-redemption details about any failures that happened
- API-received codes are now always validated locally on reception
- Added configurable redemption order to prioritize alliances
- The message about a new Gift code via API will now be posted to gift channels too
- Consolidated the embeds sent to admin during manual all alliance redemption
- Fixed inconclusive API validation not triggering auto-redemption

### Register Feature (New)
- Added `/register` command for self-registration
- Users can select their alliance manually
- Alternative to ID channel registration
- Toggled via Other Features menu

### Notification System (Major Overhaul)
- New Setup Wizard cog to easily configure a batch of common event notifications
- New Schedule Boards cog for displaying upcoming events
- New Event Templates cog to help the wizard set up events
- Improved Custom Notification creation with Event Type selection
- Notifications now auto-delete (enabled by default, configurable):
  - After the event duration is up
  - Or after 60 minutes by default if duration is not set
- Added new notification text variables:
  - %n – Event Name
  - %e – Event Time
  - %d – Event Date
  - %i – Event Emoji
- Notification view enhanced:
  - Shows Event Type & Next Occurrence
  - Notification ID visually de-emphasized

### Notification Schedule Boards
- Dedicated cog for displaying upcoming events
- Accessed via “Schedule Boards” button
- Supports boards for:
  - Channel-specific notifications
  - Server-wide notifications
- Boards auto-update:
  - On event trigger
  - On event update
  - When events reach Today / <6h / <1h
  - On bot startup
- Integrated with the Setup Wizard
- Supports pagination, filtering, timezone handling & auto-pinning

### Notification Setup Wizard
- Step 1: Channel, mention, timezone (default UTC), trigger times (default 10m, 5m, event time)
- Step 2: Interactive event selection & configuration
- Step 3: Full preview before creation
- Step 4: Confirmation & optional Schedule Board creation
- Supported events:
  - Bear Trap
  - Viking Vengeance
  - Swordland Showdown
  - Tri-Alliance Clash
  - Fortress Battle
  - Eternity's Reach
  - Castle Battle
  - KvK
  - Caesares Fury Bosses
  - Daily Reset
- Re-running the wizard updates existing wizard-created notifications in that channel
- Automatic next-occurrence calculation based on global event schedules

### Notification Templates
- New “Browse Templates” menu
- Pre-built templates for all events (title, description, thumbnail)
- Fully customizable, adjust them to your liking
- Live embed preview as you make changes

### Maintenance
- Various code optimizations and dead-code cleanup
- Squashed many other bugs (see closed issues)

##  🛠️ v1.3.0

### TL;DR Summary
- Gift Codes are now shared and distributed via API
- Minister Scheduling system for KvK prep
- Attendance tracking system for all events
- Centralized Login Handler for API operations
- Alliance and Control systems completely overhauled for speed
- Repair option to fix any issues with missing files added
- Beta option to pull the latest repository code directly

### Update System Overhaul
- **Added a few new options:**
  - `--beta` flag to pull directly from repository.
  ⚠️ **This runs unstable code:** Use at your own risk!
  - `--repair` which will attempt to repair by forcing an update to fix any missing files.
- Smart update system compares files via SHA hashing - only replaces changed files
- If requirements or cogs are missing, the bot will load but advise to run `--repair` option

### Alliance Improvements

#### Performance & Reliability
- Member add operations are now faster: **1 member per 2 seconds** without interruption
- Properly respects API rate limits to prevent delays
- Centralized queue system prevents operation conflicts via new login_handler.py
- Better error handling and user feedback

#### Enhanced Member Management
- Accept IDs in multiple formats: comma-separated OR newline-separated lists
- Smart validation checks if members already exist before API calls
- Improved progress tracking with cleaner embed updates

### Control System Overhaul

#### Speed Improvements
- Alliance control operations are now faster: **1 member per 2 seconds** without interruption
- Removed unnecessary 1-minute delays between manual all alliance checks
- Properly respects API rate limits to prevent delays

#### Logging & Maintenance
- New dedicated log file: `log/alliance_control.txt`
- Automatic log rotation (1MB max size with 1 backup)
- Console output significantly reduced - no more spam!
- Auto-removes invalid IDs (error 40004) from database
- Tracks all removed IDs for audit purposes

### Gift Operations Upgrade

#### Interface Improvements
- Reorganized menu with new `Settings` button containing:
  - Channel Management
  - Automatic Redemption
  - Channel History Scan
  - Clear Redemption Cache
- Instant validation for all new gift codes
- Periodic code validation every 2 hours
- Smart priority system for validation IDs
- Immediate processing of new messages in gift code channels
- On-demand gift code channel history scan (up to 75 messages)
- Extended menu timeouts to 2 hours
- Optimized database transactions
- Error breakdown added if any errors occurred during redemption
- For more details on errors, please check `log/gift_ops.txt`

### Login Handler (New Cog)

#### Centralized API Management
- Controls all Gift API login operations
- Maintains **1 login per 2 seconds** rate without delays
- Queue system prevents operation overlap
- Currently used by alliance cogs - more integrations coming!

### Attendance System (New Cog)
*Enhanced version of Leo's custom cog*

#### Event Tracking Features
- Track attendance for any in-game events (Bear, Swordland, KvK, etc.)
- Automatic history tracking to identify repeat no-shows
- Create and edit attendance reports for any alliance

#### Reporting Options
- **Visual reports:** Matplotlib-based structured reports
- **Text reports:** Clean formatted text
- **Export formats:** CSV, TSV, and HTML

#### Buttons
- `Mark Attendance` - Create or edit attendance reports
- `View Attendance` - Review and export existing reports
- `Settings` - Switch between matplotlib and text reports

### Minister Scheduling (New Cog)
*Enhanced version of Destrimna's custom cog*

#### SvS Prep Management
- Easy scheduling for Construction, Research, and Training days
- Dual interface: slash commands OR interactive buttons
- Settings menu for global admins with options to clear data/channels

#### Channel Integration
- Dedicated channels for each prep day
- Auto-updating slot availability display
- Comprehensive logging of all minister activities

#### Slash Commands
- `/minister_add` - Book a minister slot
- `/minister_remove` - Cancel a booking
- `/minister_list` - View all appointments
- `/minister_clear_all` - Reset all bookings

### Other Changes
- FIDs are now called IDs to avoid confusion (as they always should have been).
- Many minor changes and fixes.

## Version History

### 🛠️ v1.1.1
- Changes the bot updater to point to the new kingshot-project repository.
- Updates the windowsAutoRun.bat script to provide choice of which bot to install (WOS or KS).

### 🛠️ v1.1.0
- Significant modification of `main.py`, migrating to a new and improved Github Release-based update system. No replacement of `main.py` is needed, just restart the bot running V1.0 and it will prompt to update.
- Integration of all the latest features and fixes from the [Whiteout Bot](https://github.com/whiteout-project/bot) as appropriate. Too many changes and enhancements to list here - see the patch notes section of the Whiteout Bot for details. All features up to 1.2.0 are integrated except Gift Code redemption changes.
- Cosmetic changes to emojis and terminology, removed old references to Whiteout-specific terms.

### 🛠️ v1.0.0 (Initial Port)
- Initial release designed for Kingshot
- All API endpoints optimized for Kingshot integration
- Independent update system
- Optimized rate limit wait times
- Enhanced event management features
