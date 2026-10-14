# 🛡️ Alliances

The Alliances area is where you set up your alliance (or alliances) in the bot and manage who's in them. You add players by their in-game ID, the bot works out which kingdom they're in, and you fill in their names and Town Center levels yourself. You can also let **[Player Sync](Player-Sync)** fill them in for you from a player-data API.

This is the foundation for almost everything else: Gift Codes, Bear Tracking, Attendance, and more all work off the member lists you build here.

Note that if you want to add everyone in your alliance, you will need to go through the manual process of gathering everyone's player IDs. This is a bit tedious, but only needs to be done once. You can also have your members register themselves for the alliance using `/register` or setting up an ID Channel for them.

⚠️ Without Player Sync, the bot can't look up player names or Town Center levels. You fill them in yourself, and new members start as `Player 12345678` until you rename them (see **Naming your members** below).

---

## 🧭 Where to find it

Run `/settings` and open **Alliances**, with these buttons:

* **Add Alliance** - create a new alliance (Server Admin or higher).
* **Self-Registration** - let players add themselves to an alliance.
* **Transfer Members** - move members from one alliance to another.
* **Export Members** - export a roster to a spreadsheet file.
* **Member Kingdoms** - fill in and fix the kingdoms that gift code redemption needs.
* **Player Sync** - keep names, Town Center levels, kingdoms, power and pictures up to date from a player-data API (Global Admin). See [Player Sync](Player-Sync).
* **Main Menu** - back to the Settings menu.

Buttons above your permission level are grayed out.

### The alliance hub

Pick an alliance from the dropdown to open its own hub:

* **Manage Members** - view, add, name, transfer, export, and remove members.
* **Channel Setup** - set this alliance's ID Channel, Activity Log, Redemption Log, and Sync Log channels.
* **Edit Name** - rename the alliance.
* **Set Kingdom** - set the alliance's home kingdom (used for redemption and for new members).
* **Kingdom Lock: On/Off** - when on, only players in the home kingdom can be added.
* **Auto-remove Transfers: On/Off** - when on, members who leave the home kingdom are removed automatically.
* **History** - Town Center, nickname, power, and combat power changes over time.
* **Power Rankings** - members ranked by power/combat power.
* **Back** - return to the Alliances hub.
* **Delete Alliance** - permanently remove this alliance and all its data.

---

## 🛠️ Setting it up

1. **🛡️ Create your alliance _(required)_** Click **Add Alliance** and enter a **name**. There's one optional field, **Kingdom #**: the alliance's *home kingdom*, used to work out new members' kingdoms and to redeem their codes. It does not restrict who can join on its own; leave it blank and you can set it later. Once the alliance is created, you get two buttons. **Set Up Channels** opens Channel Setup (step 4). **Skip for Now** takes you to the alliance hub.

2. **👥 Add your members _(required)_** Open the alliance, click **Manage Members**, then **Add Members**, and paste your players' IDs (see below). The bot checks each ID against the alliance's home kingdom and adds them. If you've set up [Player Sync](Player-Sync), it looks each ID up through the API first.

3. **✏️ Name your members _(recommended)_** Without Player Sync, new members arrive as `Player 12345678`. See **Naming your members** below for the ways to fill them in.

4. **📢 Set up channels _(optional)_** Open the alliance, click **Channel Setup**, then use **Set ID Channel** (players post their in-game ID there to join), **Set Activity Log** (see **What the Activity Log records** below), **Set Redemption Log** (gift code redemption progress and summaries), or **Set Sync Log** (Player Sync progress and results, explained on [Player Sync](Player-Sync)). Each row has a **Clear** button that removes that channel again. The bot needs permission to view the channel and send messages in it.

5. **⚙️ Lock the kingdom or auto-remove transfers _(optional)_** Both toggles are off by default, see **Per-alliance options** below.

---

## ⚙️ How it works

Everything below happens as a side effect of adding members and redeeming gift codes.

1. **Work out the kingdom when a member is added.** Gift code redemption needs each member's kingdom, so when you add someone the bot checks their ID against the alliance's home kingdom. If they're in it, they're saved with that kingdom; if not, their kingdom is filled in later by **Member Kingdoms** (or you can type it in yourself). If you use Player Sync, the bot takes the kingdom the API reports instead of running that check.

2. **Keep kingdoms honest during redemption.** Every redemption tells the bot whether the stored kingdom is still right. A member who has transferred is flagged and collected on the **Members to Fix** screen under **Member Kingdoms**, ready for you to correct.

3. **Catch up on missed codes.** As soon as a member's kingdom is corrected, the bot automatically redeems any still-valid codes they missed while it was wrong.

4. **Remove transfers, only if you asked for it.** This step runs only with **Auto-remove Transfers** on, see **Per-alliance options** below. If you use Player Sync, redemption only removes a member once the API confirms they're in another kingdom. Anyone the API doesn't confirm is flagged instead. There's also a safety cap. If 3 or more members of an alliance, and more than a fifth of it, look like they left the kingdom at once, the bot removes nobody and flags them instead. That many at once almost always means the player data was wrong, not that your alliance emptied.

5. **Names and Town Center levels stay as you set them, unless Player Sync updates them.** Without Player Sync, nothing overwrites them. What you type is what sticks. If Player Sync's Name or Town Center level field is set, each sync writes the API's value whenever it differs from yours. Every change is recorded in **History**.

Note: the bot cannot discover new in-game members for you. Either add new players yourself, or let them self-register.

---

## 🙋 Using it day to day

### Adding members

Open the alliance, click **Manage Members**, then **Add Members**. In the box you can paste any of: a single ID, several IDs separated by commas or on separate lines, or a whole CSV/TSV export. You'll see a live progress message with three running tallies: **Successfully Added**, **Failed** (IDs that were invalid or in the wrong kingdom), and **Already Exists**. If the bot restarted part-way through and the original progress message is gone, it sends you the final result by direct message instead.

If your pasted data (or the file behind the **Import** button) has a header row with **Name**, **TC Level**, or **Kingdom** columns, those values are applied as the members are added. That's the quickest way to bring in a full roster complete with names.

### The member list

The **Manage Members** screen is your roster. Each member shows their nickname, Town Center level (e.g. "TC 10-4"), ID, and kingdom. The controls:

* **Sort** - cycle through Town Center level, name, ID, or kingdom order.
* **Filter / Clear Filter** - narrow the list by name, ID, or kingdom.
* **Unnamed (n)** - show only the members still called `Player 12345678`.
* **Add Members** - add by ID or paste a list.
* **Select IDs** - pick several members at once by pasting their IDs.
* **Edit** - set the selected member's name, Town Center level, kingdom, Power, and Combat Power.
* **Bulk Edit** - set many members at once, one `id, name, level, kingdom, power, CP` per line.
* **Remove (n)** - remove the members you've selected.
* **Transfer (n)** - move the selected members to another alliance.
* **Import / Export** - bulk-import from a CSV file, or export the current view to a spreadsheet.
* **Back** - return to the alliance hub.

### Naming your members

If you use [Player Sync](Player-Sync) with its Name field set, names fill themselves in on each sync. A sync also replaces a name you typed by hand when the API's name is different.

Otherwise, you fill them in yourself. There are three ways. Pick whichever suits the job:

* **One member** - select them and press **Edit**. Name, Town Center level, kingdom, Power, and Combat Power are all in one small form; leave a field blank to keep it as it is.
* **Many at once** - press **Bulk Edit** and type one member per line as `id, name, level, kingdom, power, CP`. The box comes pre-filled with the members you're looking at, so it's usually a matter of typing over the placeholders. Power and CP are optional, so `id, name, level, kingdom` lines still work.
* **From a spreadsheet** - **Export** the alliance, fill in the Name (and TC Level, Kingdom, Power, or Combat Power) columns, then **Import** the file back.

Town Center levels accept either the number or the in-game label, so `80` and `TC 10` both work. Power and Combat Power accept the full number or a shortened one, so `134512345` and `134.5M` both work. In **Bulk Edit**, leave out thousands separators, because commas separate the fields. Every Power or Combat Power you enter is recorded in the member's history, the same as a screenshot reading.

### Removing and transferring members

To remove members, select them and click **Remove (n)**, then **Confirm Remove**. This is permanent. To move members to a different alliance, select them and click **Transfer (n)**, then choose the target alliance. A transfer is instant and clean: the member leaves the old alliance the moment they join the new one, so they're never counted in both. If the target alliance has **Kingdom Lock** on, members from another kingdom stay where they are. The result lists them as skipped.

### What the Activity Log records

Once an alliance has an Activity Log channel, the bot posts there every time the roster changes:

* **Members Added to Alliance** - how many were added, failed, or were already in the alliance, the IDs in each group, and which admin ran it.
* **Bulk Member Removal** - the members an admin removed, by ID and name (the first 20, then a count of the rest).
* **Member Transfer** - posted in both alliances, one showing who left and where they went, the other showing who arrived and where from.
* **Member Auto-removed** - members dropped because redemption, a kingdom scan or [Player Sync](Player-Sync) found they had left the alliance's kingdom. Only appears with **Auto-remove Transfers** on.
* **Auto-removal Held Back** - posted instead when 3 or more members, and more than a fifth of the alliance, looked transferred at once. Nobody was removed. You'll find them flagged under **Member Kingdoms → Members to Fix**.
* **Detecting Member Kingdoms** - a live progress message while the bot fills in missing kingdoms, updated in place until it finishes as **Member Kingdom Detection Complete**.

💡 Each alliance has its own Activity Log channel. Point several alliances at the same channel for one combined feed, or give each its own.

### History and rankings

**History** keeps a record of each member's **Castle Changes**, **Nickname Changes**, **Power Changes**, and **Combat Power Changes** (showing old ➜ new with the date), which you can filter to the last 24 hours, the last 7 days, or a custom window like `3d` or `2mo`, see [Alliance History](Alliance-History). **Power Rankings** lists your members from highest power down, with combat power and attendance alongside.

### Letting players register themselves

Instead of adding everyone by hand, you can let players add themselves two ways:

* **/register** - a player runs `/register <id> <alliance>` to link their in-game ID to their Discord account. Off by default; turn it on with the **Self-Registration** toggle (Global Admin).
* **ID Channel** - set a channel under **Channel Setup → ID Channel**; players post their in-game ID there and the bot adds them.

See **[Member Registration](Member-Registration)** for the accepted formats, the multi-kingdom rules, and the ID-channel settings.

---

## ⚙️ Per-alliance options

All available to an admin of that alliance:

| Option | Description |
|---|---|
| 🌐 **Set Kingdom** | The alliance's **home kingdom**. Used to redeem codes and to work out new members' kingdoms. On its own it never rejects anyone. |
| 🔒 **Kingdom Lock** | When on, only players in the home kingdom can be added to this alliance. Set a home kingdom first, then flip the lock on. Off by default. |
| 🚪 **Auto-remove Transfers** | When on, a member that redemption or Player Sync shows to have left the home kingdom is removed and logged. If you use Player Sync, redemption only removes members the API confirms. Off by default, ignored for multi-kingdom alliances, and capped so one run can never clear out a roster (see below). |

Channels are set separately under **Channel Setup** (see **Setting it up** step 4).

---

## ❓ Tips & troubleshooting

**"I added an ID but it came back as Failed."**
* Either the number isn't a valid in-game player ID, or the player isn't in this alliance's kingdom (with **Kingdom Lock** on, that's a hard no). Failed and already-added IDs are listed separately on the progress message, so you can see exactly which ones didn't go in.

**"A member's kingdom is wrong."**
* Redemption spots this on its own and files them under **Member Kingdoms → Members to Fix**, where you can set the right kingdom (individually or for a whole transferred group). Fixing it also redeems the codes they missed.

**"A member vanished from my list."**
* If **Auto-remove Transfers** is on for that alliance, a member who left its kingdom is removed automatically, so check the Activity Log for the entry. If it was a mistake, just add them back by ID. If the Activity Log shows nothing and no admin removed them, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The log says an auto-removal was held back. What does that mean?"**
* The last redemption run or sync found that 3 or more members, and more than a fifth of that alliance, looked like they had left the home kingdom. When that happens, the bot removes nobody. It usually means the player data was wrong for a while, for example while the game is down or mid-update. That's exactly when an automatic cleanup would do real damage. The members are flagged instead. Open **Member Kingdoms -> Members to Fix** to see them. If the transfers were genuine, dismiss them there with **Dismiss Warnings** and the roster catches up.

**"Nothing ever appears in my Activity Log channel."**
* The bot only posts when the roster changes, so a quiet alliance produces nothing. If members were added or removed and the channel stayed empty, the bot is missing view or send permission there. Fix the permission and set the channel again under **Channel Setup**.

**"Players say `/register` doesn't work."**
* **Self-Registration** is a single bot-wide toggle (Global Admin), not a per-alliance setting, so turning it on covers every alliance at once. An ID Channel works whether it's on or off, so that's the quicker route if you only want players posting IDs.

---

_See also: **[Member Kingdoms](Member-Kingdoms)** for filling in and fixing member kingdoms, **[Player Sync](Player-Sync)** for keeping member details up to date from an API, and **[Alliance History](Alliance-History)** for the change log._
