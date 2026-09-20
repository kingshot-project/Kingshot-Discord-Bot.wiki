# 🗺️ Member Kingdoms

The Gift Redemption API needs to know which in-game **kingdom** each of your members belongs to before it will hand out a gift code reward. That means every member on your list needs a kingdom on file, and a handful of them may have the wrong one or none at all. Member Kingdoms is the toolkit that fills those in for you, mostly at the press of a button, and lets you correct the odd member by hand.

Most of your members are already sorted and will keep redeeming without you lifting a finger.

⚠️ Member Kingdoms is **Global Admin only**. Other admin tiers see the button grayed out.

---

## 🧭 Where to find it

Run `/settings` and open **Alliances**, then press **Member Kingdoms**. You will land on the Member Kingdoms menu with these buttons:

* **Wrong Kingdoms** - opens the list of members the Gift Redemption API rejected during redemption, so you can set their real kingdom, fix a whole transferred group at once, or have the bot search for it.
* **Auto-bind Alliances** - looks at each alliance's members and sets the alliance's home kingdom to the one most of them share; alliances whose members are genuinely split across kingdoms are marked Multistate instead.
* **Assign Kingdom to Missing** - gives every member who has no kingdom on file their alliance's home kingdom, instantly and without any calls to the Gift Redemption API.
* **Detect Missing Kingdoms** - for the leftover members whose kingdom still is not known, asks the Gift Redemption API to work it out in the background, one member at a time.
* **Multi-Kingdom Alliances** - open a list to mark or unmark alliances whose members come from many different kingdoms (public or mixed alliances).

---

## 🛠️ Setting it up

This is a one-time migration you run after updating. Do the three steps in order and the vast majority of your roster is done in seconds.

1. **Auto-bind Alliances _(required)_** Do this first. It reads the kingdoms your members already have and binds each alliance to the kingdom the majority are in. Alliances with no clear majority are auto-flagged Multistate so they are never forced into the wrong kingdom.
2. **Assign Kingdom to Missing _(required)_** Any member with a blank kingdom now inherits their alliance's home kingdom. This is instant and sends no requests to the Gift Redemption API, so it clears the bulk of the "missing kingdom" count immediately.
3. **Detect Missing Kingdoms _(optional)_** Only worth running if members remain without a kingdom, usually people who moved to a different kingdom than their alliance. This asks the Gift Redemption API to find each one. It runs in the background and is deliberately slow, roughly 30 minutes per member, and it never sends any rewards, it only reads.

⚠️ Steps 1 and 2 are instant and safe to run anytime. Step 3 makes live requests, so only run it when there are genuinely unknown members left to fix.

---

## ⚙️ How it works

1. **Home kingdom.** Each alliance gets a home kingdom, the kingdom its members mostly live in. New members added to that alliance default to it.
2. **Probe.** When the bot needs to confirm or discover a member's kingdom, it sends a deliberately invalid gift code. The Gift Redemption API checks the player and kingdom before it ever looks at the code, so a wrong kingdom comes back as "no such player here" and the right kingdom comes back as "that code does not exist". That is how the bot learns the correct one without ever redeeming anything.
3. **Transfer-aware search.** Because in-game kingdom transfers only move a city a limited distance, the bot checks the kingdoms nearest the member's last-known or alliance kingdom first, so it usually finds the answer without scanning far.
4. **Detection runs in the background, and gift codes always come first.** It runs as a low-priority background job. The moment a gift code needs redeeming, detection steps aside, lets the whole redemption finish, then picks up exactly where it left off, even across a bot restart.
5. **Fixing a kingdom redeems the missed codes.** Whenever a member's correct kingdom gets set (by you or by detection), the bot automatically redeems any still-valid codes they missed while their kingdom was wrong, so they catch up on their own.
6. **Multistate.** An alliance whose members are spread across several kingdoms is flagged Multistate and is never bound to a single kingdom; its members simply keep their own individual kingdoms.

---

## 🙋 Using it day to day

### Adding new members
You do not need to do anything special. When you add a member (through Manage Members, or through an ID channel or self-registration, see [Member Registration](Member-Registration)), the bot works out their kingdom automatically. If their alliance has a home kingdom they are usually confirmed in one quick check; otherwise their kingdom is filled in later by Detect Missing Kingdoms, and they will still show up on your roster in the meantime.

### Fixing members flagged during redemption
After a redemption run, the summary may say a few members "have no kingdom on file" or are "no longer in the kingdom on file". That is normal, especially after a kingdom transfer event. Members with no kingdom are cleared by Assign Kingdom to Missing (and then Detect Missing Kingdoms for any leftovers). Members with the wrong kingdom are collected on the **Wrong Kingdoms** screen, which gives you four ways to fix them:

* **Pick a member** from the list and type their correct kingdom - they redeem again right away.
* **Set All to Kingdom** - put every listed member in one kingdom at once. Use this when a whole group transferred to the same new kingdom together.
* **Detect Kingdoms** - have the bot search the Gift Redemption API for each member's kingdom in the background. Good when you do not know where they went.
* **Clear List** - dismiss the warnings. Any member who is still in the wrong kingdom simply reappears after the next redemption.

### Setting kingdoms by hand in Manage Members
You can also set kingdoms from your roster. Open **Alliances -> Manage Members**, pick an alliance, then:

* Select one member and press **Edit** to set their **name**, **Town Center level**, **kingdom**, **Power** and **Combat Power** in one small form.
* Press **Bulk Edit** to set many members at once, one `id, name, level, kingdom, power, CP` per line (the box is pre-filled with the members you are looking at).
* Or export the alliance, fill in the **Kingdom** column in a spreadsheet, and import the file back - the kingdoms apply to everyone in it.

Any kingdom you set here clears that member's wrong-kingdom warning, exactly like the Wrong Kingdoms screen does.

### Marking a mixed alliance
If you run a public or mixed alliance where members come from all over, open **Multi-Kingdom Alliances**, pick the alliance from the list, and it toggles between normal and Multistate. Multistate alliances never get bound to one kingdom, and their members keep redeeming with their own individual kingdoms.

---

## ⚙️ Home kingdom vs kingdom lock

These sound similar but do different jobs, and keeping them separate is what stops a cleanup from accidentally kicking members out.

| Concept | What it is | Does it reject anyone? |
|---|---|---|
| **Home kingdom** | The kingdom an alliance's members mostly share. Used as the default for new members and to help resolve kingdoms. Set automatically by Auto-bind, or by you with the **Set Kingdom** button on the alliance. | No. It never blocks a member from being added or redeeming. |
| **Kingdom lock** | A deliberate restriction you turn on with the **Kingdom Lock** toggle on the alliance's hub. It uses the alliance's home kingdom, so you set a home kingdom first, then flip the lock on. | Yes. Only members in that exact kingdom can be added to the alliance. |

💡 Setting a home kingdom and turning on the lock are two separate actions, on purpose. **Set Kingdom** only ever sets the home kingdom and never locks anything, so cleanup and everyday kingdom-setting can't accidentally shut anyone out. The **Kingdom Lock** toggle is the only thing that restricts who can be added, and only when you deliberately switch it on. Auto-bind likewise only sets home kingdoms, so running the migration never locks an alliance.

---

## ❓ Tips & troubleshooting

**"A redemption run showed a few members with the wrong or missing kingdom. Did something break?"**
* No, that is expected, especially right after an in-game kingdom transfer event. For members with no kingdom, run Assign Kingdom to Missing. For members with the wrong kingdom, open Wrong Kingdoms and either type the correct kingdom or use Set All to Kingdom. They will redeem fine next time.

**"Detecting a kingdom is taking forever."**
* That is normal. Searching for one member's kingdom can take around 30 minutes, because the bot checks members one at a time to stay well under the Gift Redemption API's limits. It runs in the background and never holds up gift codes, so you can leave it going. If you already know a member's kingdom, setting it by hand (Wrong Kingdoms, or Manage Members -> Edit) is instant.

**"I set a member's kingdom. Do I have to redeem the old codes for them manually?"**
* No. As soon as you set the correct kingdom, the bot queues a catch-up that redeems any still-valid codes they missed. You do not need to run anything.

**"A whole group transferred to a new kingdom and they are all flagged."**
* Open Wrong Kingdoms and use **Set All to Kingdom**: enter the new kingdom once and it applies to every listed member at the same time, instead of detecting them one slow member at a time.

**"I run a public alliance with members from everywhere. Auto-bind won't bind it."**
* That is correct. The bot detected the mix and left it as Multistate on purpose, so it is never forced into one wrong kingdom. Its members still redeem using their own kingdoms. You can confirm or set this yourself under Multi-Kingdom Alliances.

**"Auto-bind left an alliance unbound, and it is not multistate."**
* That alliance just does not have enough members with a known kingdom yet for the bot to pick a majority. If you know the kingdom, set it yourself: open Alliances, pick the alliance, press **Set Kingdom** and enter the number. Then come back and run Assign Kingdom to Missing to fill its members. If you do not know the kingdom, run Detect Missing Kingdoms to discover it. If the alliance has plenty of members with known kingdoms and still will not bind, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"A new member was added but has no kingdom yet."**
* If their alliance had no home kingdom, the bot could not guess it at add time. Set it yourself under Manage Members -> Edit, or run Detect Missing Kingdoms and it will find and fill in their kingdom.

---

_See also: **[Gift Codes](Gift-Codes)** for the redemption that these kingdoms feed._
