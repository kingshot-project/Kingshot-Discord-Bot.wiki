# 🛡️ Alliances

The Alliances area is where you set up your alliance (or alliances) in the bot and manage who's in them. You add players by their in-game ID, the bot works out which kingdom they're in, and you fill in their names and Town Center levels yourself. You can also let **[Player Sync](Player-Sync)** fill them in from a player-data API.

This is the foundation for almost everything else: Gift Codes, Bear Tracking, Attendance, and more all work off the member lists you build here.

If you want to add everyone in your alliance, you need to gather everyone's player IDs by hand. This is a bit tedious, but only needs to be done once. Members can also register themselves with `/register` or through an ID Channel.

⚠️ Without Player Sync, the bot can't look up player names or Town Center levels. New members start as `Player 12345678` until you rename them (see **Naming your members** below).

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

1. **🛡️ Create your alliance _(required)_** Click **Add Alliance** and enter a **name**. The optional **Kingdom #** field is the alliance's *home kingdom* (see **Per-alliance options** below). You can leave it blank and set it later. After creating the alliance, **Set Up Channels** opens Channel Setup (step 4) and **Skip for Now** takes you to the alliance hub.

2. **👥 Add your members _(required)_** Open the alliance, click **Manage Members**, then **Add Members**, and paste your players' IDs (see below). The bot checks each ID against the alliance's home kingdom and adds them. If you've set up [Player Sync](Player-Sync), it looks each ID up through the API first.

3. **✏️ Name your members _(recommended)_** Without Player Sync, new members arrive as `Player 12345678`. See **Naming your members** below.

4. **📢 Set up channels _(optional)_** Open the alliance and click **Channel Setup**. Use **Set ID Channel** (players post their in-game ID there to join), **Set Activity Log** (see **What the Activity Log records** below), **Set Redemption Log** (gift code redemption progress and summaries), or **Set Sync Log** (Player Sync results, see [Player Sync](Player-Sync)). Each row has a **Clear** button. The bot needs permission to view the channel and send messages in it.

5. **⚙️ Lock the kingdom or auto-remove transfers _(optional)_** Both toggles are off by default. See **Per-alliance options** below.

---

## ⚙️ How it works

1. **Work out the kingdom when a member is added.** Gift code redemption needs each member's kingdom. When you add someone, the bot checks their ID against the alliance's home kingdom. If they're in it, they're saved with that kingdom. If not, **Member Kingdoms** fills it in later, or you type it in yourself. If you use Player Sync, the bot takes the kingdom the API reports instead.

2. **Keep kingdoms honest during redemption.** Every redemption tells the bot whether the stored kingdom is still right. A member who has transferred is flagged under **Member Kingdoms → Members to Fix**, ready for you to correct.

3. **Catch up on missed codes.** As soon as a member's kingdom is corrected, the bot redeems any still-valid codes they missed while it was wrong.

4. **Remove transfers, only if you asked for it.** This runs only with **Auto-remove Transfers** on. If you use Player Sync, redemption only removes a member once the API confirms they're in another kingdom. Anyone the API doesn't confirm is flagged instead. There's also a safety cap. If 3 or more members of an alliance, and more than a fifth of it, look like they left the kingdom at once, the bot removes nobody and flags them instead. That many at once almost always means the player data was wrong, not that your alliance emptied.

5. **Names and Town Center levels stay as you set them, unless Player Sync updates them.** Without Player Sync, nothing overwrites what you type. If Player Sync's Name or Town Center level field is set, each sync writes the API's value whenever it differs from yours. Every change is recorded in **History**.

The bot can't discover new in-game members for you. Add new players yourself, or let them self-register.

---

## 🙋 Using it day to day

### Adding members

Open the alliance, click **Manage Members**, then **Add Members**. Paste a single ID, several IDs separated by commas or on separate lines, or a whole CSV/TSV export. If the bot restarts part-way through and the progress message is gone, it sends you the final result by direct message.

If your pasted data (or the file behind the **Import** button) has a header row with **Name**, **TC Level**, or **Kingdom** columns, those values are applied as the members are added. That's the quickest way to bring in a full roster complete with names.

### The member list

The **Manage Members** screen is your roster. The controls:

* **Sort** - cycle through Town Center level, name, ID, kingdom, or troop tier order.
* **Filter / Clear Filter** - narrow the list by name, ID, kingdom, or highest troop tier, like `10` for members with a T10 troop or better.
* **Unnamed (n)** - show only the members still called `Player 12345678`.
* **Add Members** - add by ID or paste a list.
* **Select IDs** - pick several members at once by pasting their IDs.
* **Edit** - set the selected member's name, Town Center level, kingdom, Power, and Combat Power.
* **Bulk Edit** - set many members at once, one `id, name, level, kingdom, power, CP` per line.
* **Remove (n)** - remove the members you've selected.
* **Transfer (n)** - move the selected members to another alliance.
* **Import / Export** - bulk-import from a CSV file, or export the current view to a spreadsheet. The export can include troop tiers.

When [Player Sync](Player-Sync) has troop tiers for your members, each member shows them as `Troops T10/T9/T10` (Infantry, Cavalry and Archer).
* **Back** - return to the alliance hub.

### Naming your members

If you use [Player Sync](Player-Sync) with its Name field set, names fill themselves in on each sync.

Otherwise, you fill them in yourself in one of three ways:

* **One member** - select them and press **Edit**. Leave a field blank to keep it as it is.
* **Many at once** - press **Bulk Edit** and type one member per line as `id, name, level, kingdom, power, CP`. The box comes pre-filled with the members you're looking at. Power and CP are optional. `id, name, level, kingdom` lines still work.
* **From a spreadsheet** - **Export** the alliance, fill in the Name (and TC Level, Kingdom, Power, or Combat Power) columns, then **Import** the file back.

Town Center levels accept the number or the in-game label: `80` and `TC 10` both work. Power and Combat Power accept the full number or a shortened one: `134512345` and `134.5M` both work. In **Bulk Edit**, leave out thousands separators, because commas separate the fields. Every Power or Combat Power you enter is recorded in the member's history, the same as a screenshot reading.

### Removing and transferring members

To remove members, select them and click **Remove (n)**, then **Confirm Remove**. This is permanent. To move members to a different alliance, select them and click **Transfer (n)**, then choose the target alliance. The member leaves the old alliance the moment they join the new one. If the target alliance has **Kingdom Lock** on, members from another kingdom stay where they are and are listed as skipped.

### What the Activity Log records

Once an alliance has an Activity Log channel, the bot posts there every time the roster changes:

* **Members Added to Alliance** - who was added, failed, or already in the alliance, and which admin ran it.
* **Bulk Member Removal** - the members an admin removed, by ID and name.
* **Member Transfer** - posted in both alliances: who left and where they went, and who arrived and where from.
* **Member Auto-removed** - members dropped because redemption, a kingdom scan or [Player Sync](Player-Sync) found they had left the alliance's kingdom. Only appears with **Auto-remove Transfers** on.
* **Auto-removal Held Back** - posted instead when the safety cap stopped a removal. Nobody was removed. They're flagged under **Member Kingdoms → Members to Fix**.
* **Detecting Member Kingdoms** - a progress message while the bot fills in missing kingdoms, ending as **Member Kingdom Detection Complete**.

💡 Point several alliances at the same Activity Log channel for one combined feed, or give each its own.

### History and rankings

**History** records each member's **Castle Changes**, **Nickname Changes**, **Power Changes**, and **Combat Power Changes** (old ➜ new, with the date). You can filter it to the last 24 hours, the last 7 days, or a custom window like `3d` or `2mo`. See [Alliance History](Alliance-History). **Power Rankings** lists your members from highest power down, with combat power and attendance alongside.

### Letting players register themselves

Players can add themselves in two ways:

* **/register** - a player runs `/register <id> <alliance>` to link their in-game ID to their Discord account. Off by default. Turn it on with the **Self-Registration** toggle (Global Admin).
* **ID Channel** - set a channel under **Channel Setup → ID Channel**. Players post their in-game ID there and the bot adds them.

See **[Member Registration](Member-Registration)** for the accepted formats, the multi-kingdom rules, and the ID-channel settings.

---

## ⚙️ Per-alliance options

All available to an admin of that alliance:

| Option | Description |
|---|---|
| 🌐 **Set Kingdom** | The alliance's **home kingdom**. Used to redeem codes and to work out new members' kingdoms. On its own it never rejects anyone. |
| 🔒 **Kingdom Lock** | When on, only players in the home kingdom can be added to this alliance. Set a home kingdom first, then flip the lock on. Off by default. |
| 🚪 **Auto-remove Transfers** | When on, a member that redemption or Player Sync shows to have left the home kingdom is removed and logged. Off by default, ignored for multi-kingdom alliances, and held back by the safety cap (see **How it works**). |

---

## ❓ Tips & troubleshooting

**"I added an ID but it came back as Failed."**
* Either the number isn't a valid in-game player ID, or the player isn't in this alliance's kingdom (with **Kingdom Lock** on, that's a hard no). The progress message lists failed and already-added IDs separately.

**"A member's kingdom is wrong."**
* Redemption spots this on its own and files them under **Member Kingdoms → Members to Fix**. There you can set the right kingdom for one member or a whole transferred group.

**"A member vanished from my list."**
* With **Auto-remove Transfers** on, a member who left the alliance's kingdom is removed automatically. Check the Activity Log for the entry. If it was a mistake, add them back by ID. If the Activity Log shows nothing and no admin removed them, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The log says an auto-removal was held back. What does that mean?"**
* The safety cap stopped it. It usually means the player data was wrong for a while, for example while the game is down or mid-update. That's exactly when an automatic cleanup would do real damage. Open **Member Kingdoms -> Members to Fix** to see the flagged members. If the transfers were genuine, dismiss them there with **Dismiss Warnings** and the roster catches up.

**"Nothing ever appears in my Activity Log channel."**
* The bot only posts when the roster changes. If members were added or removed and the channel stayed empty, the bot is missing view or send permission there. Fix the permission and set the channel again under **Channel Setup**.

**"Players say `/register` doesn't work."**
* **Self-Registration** is a single bot-wide toggle (Global Admin), not a per-alliance setting. An ID Channel works whether it's on or off. That's the quicker route if you only want players posting IDs.

---

_See also: **[Member Kingdoms](Member-Kingdoms)** for filling in and fixing member kingdoms, **[Player Sync](Player-Sync)** for keeping member details up to date from an API, and **[Alliance History](Alliance-History)** for the change log._
