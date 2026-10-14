# 🔐 Permissions

Permissions controls **who can manage the bot** and how much each person can touch. The bot uses four admin tiers, from the all-powerful Bot Owner down to admins limited to a single alliance, and this is where you add other admins and set what each one can reach. Any tier below Bot Owner can also be handed to a Discord role, so everyone holding that role inherits it.

The very first person to run `/settings` on a fresh bot automatically becomes the first Global Admin (and Bot Owner), so there's nothing to set up to get started. You come here when you want to give someone else admin access.

---

## 🧭 Where to find it

Run `/settings` and open **Permissions** (this menu is **Global Admin only**), which has these controls:

* **+ Add admin (pick a user)…** - pick a Discord user to make them an admin.
* **Open an admin…** - pick an existing admin to change their tier or remove them.
* **View Audit Log** - a history of every permission change (who added, changed, or removed whom).
* **Manage Roles** - grant a tier to a Discord role instead of to one person.
* **Claim Bot Owner** - only shown if the bot has no owner yet; the first Global Admin to click it becomes the permanent owner.
* **Back** - return to the Settings menu.

---

## 👤 The admin tiers

Higher tiers can do everything the lower ones can.

| Tier | Can access |
|---|---|
| 👑 **Bot Owner** | Everything a Global Admin can, and is the one permanent "anchor" account. It can only change hands through **Transfer Owner**. |
| 🎖️ **Global Admin** | All alliances on all servers, plus admin management and the bot-wide settings. You can have several. |
| 🛡️ **Server Admin** | Every alliance that belongs to their Discord server - including ones added later. |
| 📌 **Alliance Admin** | Only the specific alliance (or alliances) they're assigned to. |

When someone holds more than one grant, their own plus one or more from roles, the broadest tier wins and any alliance assignments are added together.

---

## 🛠️ Adding and managing admins

### Adding an admin

1. **👤 Pick the person _(required)_** On the Permissions menu, use **+ Add admin (pick a user)…** and choose the Discord user. (If they're already an admin, the bot tells you to open them from the list instead.)

2. **🎚️ Choose their tier _(required)_** On the Add Admin screen, the **Tier** dropdown offers **Global Admin**, **Server Admin**, or **Alliance Admin**. It defaults to **Server Admin**, which is the safe middle choice (all alliances on their server, nothing to pick).

3. **📌 Pick alliances _(required for Alliance Admin)_** If you choose **Alliance Admin**, a second dropdown appears. Select the specific alliance(s) they'll be limited to.

4. **✅ Save _(required)_** Click **Add Admin**. That's it, they can now use the bot at their tier.

### Editing or removing an admin

Open someone from the **Open an admin…** dropdown to reach their screen. From there you can change their **Tier** (and, for an Alliance Admin, which alliances they get) and click **Save**, or click **Remove Admin** and confirm. One safety rule applies here: you **can't remove yourself if you're the last Global Admin**, so promote someone else to **Global Admin** first.

### Transferring ownership

The **Bot Owner** is a single permanent account that can't be deleted, so handing it over has its own flow. Open your _own_ admin entry and click **Transfer Owner**, pick another **Global Admin** to receive it, and confirm. You become a regular Global Admin and they become the Owner.

⚠️ **Bot Owner is a permission tier, not control of the bot itself.** Whoever hosts the bot (the person with the bot token and access to the machine and its databases) keeps full control no matter who holds this tier, and can always restore their own access. Transferring ownership only changes who the bot treats as its top admin. If you're genuinely handing the whole bot over to someone else, the hosting has to move across as well.

---

## 👥 Granting a tier to a Discord role

Instead of adding people one at a time, you can attach a tier to a Discord role. Every member who holds that role inherits the tier, and they lose it again the moment the role is taken away, so your officer role can carry your admin access and you never touch this menu when someone joins or leaves the team.

Click **Manage Roles** on the Permissions menu to reach the **Role Grants** screen, which works exactly like the admin list:

* **+ Add role grant (pick a role)…** - pick a Discord role, choose **Global Admin**, **Server Admin**, or **Alliance Admin** on the next screen (with the alliance picker for the Alliance tier), then click **Add Role Grant**.
* **Open a role grant…** - pick an existing grant to change its tier or scope with **Save**, or click **Remove Grant** and confirm.
* **Back** - return to the admin list.

**Bot Owner cannot be granted to a role.** It is a single account by design, and only **Transfer Owner** moves it.

A role granted **Server Admin** only counts in the Discord server the grant was made in. Someone holding that role in a different server the bot is in gets nothing from it there. Global and Alliance grants work from any server, the same as they do for a person.

---

## ⚙️ What each tier can actually do

Being able to open a feature doesn't mean every button inside it is available to you. Some actions are reserved for higher tiers, and buttons above your level show grayed out rather than hidden.

| Action | Lowest tier that can do it |
|---|---|
| View and manage your own alliances' members, gift codes, attendance, bear data, etc. | Any admin (scoped to the alliances you cover) |
| Add an alliance, export members | Server Admin |
| Transfer members | Server Admin - or an Alliance Admin who covers two or more alliances |
| Manage admins and role grants (this Permissions menu) | Global Admin |
| Self-Registration, Member Kingdoms, Player Sync, and setting a global default theme | Global Admin |
| Gift Codes: Redemption Priority, Set Test ID, Clear Redemption Cache | Global Admin |
| Maintenance: Updates, Backups, Bot Health / restart, Bot Presence, External OCR service | Global Admin |

---

## ❓ Tips & troubleshooting

**"Should this person be a Server Admin or an Alliance Admin?"**
* Use **Alliance Admin** only when you want someone limited to specific alliances, otherwise **Server Admin**. Switching a Server Admin down to Alliance tier narrows their access, and the bot warns you when it does.

**"Should I add people or grant a role?"**
* Grant a role when the access belongs to a job rather than a person, such as your officers or your gift code team, because Discord then handles the comings and goings for you. Add people directly when the access is personal, and always for your own account, so you cannot lock yourself out by editing a role.

**"Someone still has access after I took their role away."**
* Role grants are cached for a few seconds so the bot does not re-check Discord on every button press. Wait a moment and try again.

**"The person I want to hand ownership to isn't in the Transfer Owner list."**
* **Transfer Owner** only offers existing **Global Admins**, so promote them to that tier first, then start the transfer.

**"I just added or removed an admin but nothing changed yet."**
* Admin changes take a few seconds to take effect. Give it a moment and try again. Menus that are already open check access again on every click. Someone you removed is refused at their next click, even if their menu is still open.
