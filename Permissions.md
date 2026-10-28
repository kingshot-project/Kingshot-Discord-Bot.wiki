# 🔐 Permissions

Permissions controls **who can manage the bot** and how much each person can touch. The bot uses four admin tiers, from the Bot Owner down to admins limited to a single alliance. Any tier below Bot Owner can also be given to a Discord role.

The first person to run `/settings` on a fresh bot becomes the first Global Admin (and Bot Owner). You come here when you want to give someone else admin access.

---

## 🧭 Where to find it

Run `/settings` and open **Permissions**. This menu is **Global Admin only**.

* **+ Add admin (pick a user)…** - pick a Discord user to make them an admin.
* **Open an admin…** - pick an existing admin to change their tier or remove them.
* **View Audit Log** - a history of every permission change (who added, changed, or removed whom).
* **Manage Roles** - grant a tier to a Discord role instead of to one person.
* **Claim Bot Owner** - only shown if the bot has no owner yet. The first Global Admin to click it becomes the permanent owner.
* **Back** - return to the Settings menu.

---

## 👤 The admin tiers

Higher tiers can do everything the lower ones can.

| Tier | Can access |
|---|---|
| 👑 **Bot Owner** | Everything a Global Admin can, and is the one permanent "anchor" account. It can only change hands through **Transfer Owner**. |
| 🎖️ **Global Admin** | All alliances on all servers, plus admin management and the bot-wide settings. You can have several. |
| 🛡️ **Server Admin** | Every alliance that belongs to their Discord server, including ones added later. |
| 📌 **Alliance Admin** | Only the specific alliance (or alliances) they're assigned to. |

When someone holds more than one grant (their own plus one or more from roles), the broadest tier wins and their alliance assignments are added together.

---

## 🛠️ Adding and managing admins

### Adding an admin

1. **👤 Pick the person _(required)_** On the Permissions menu, use **+ Add admin (pick a user)…** and choose the Discord user. If they're already an admin, open them from the list instead.

2. **🎚️ Choose their tier _(required)_** On the Add Admin screen, the **Tier** dropdown offers **Global Admin**, **Server Admin**, or **Alliance Admin**. It defaults to **Server Admin**: all alliances on their server, nothing to pick.

3. **📌 Pick alliances _(required for Alliance Admin)_** For **Alliance Admin**, a second dropdown appears. Select the alliance(s) they'll be limited to.

4. **✅ Save _(required)_** Click **Add Admin**.

### Editing or removing an admin

Open someone from the **Open an admin…** dropdown. Change their **Tier** (and, for an Alliance Admin, their alliances) and click **Save**, or click **Remove Admin** and confirm. You **can't remove yourself if you're the last Global Admin**. Promote someone else to **Global Admin** first.

### Transferring ownership

The **Bot Owner** is a single permanent account that can't be deleted. To hand it over, open your _own_ admin entry, click **Transfer Owner**, pick another **Global Admin** to receive it, and confirm. You become a regular Global Admin and they become the Owner.

⚠️ **Bot Owner is a permission tier, not control of the bot itself.** Whoever hosts the bot (the person with the bot token and access to the machine and its databases) keeps full control no matter who holds this tier, and can always restore their own access. If you're handing the whole bot over to someone else, the hosting has to move across as well.

---

## 👥 Granting a tier to a Discord role

You can attach a tier to a Discord role instead of adding people one at a time. Every member who holds that role inherits the tier and loses it when the role is taken away. Your officer role can carry your admin access, and you never touch this menu when someone joins or leaves the team.

Click **Manage Roles** on the Permissions menu to reach the **Role Grants** screen. It works like the admin list:

* **+ Add role grant (pick a role)…** - pick a Discord role, choose **Global Admin**, **Server Admin**, or **Alliance Admin** on the next screen (with the alliance picker for the Alliance tier), then click **Add Role Grant**.
* **Open a role grant…** - pick an existing grant to change its tier or scope with **Save**, or click **Remove Grant** and confirm.
* **Back** - return to the admin list.

**Bot Owner cannot be granted to a role.** Only **Transfer Owner** moves it.

A role granted **Server Admin** only counts in the Discord server the grant was made in. Global and Alliance grants work from any server, the same as they do for a person.

---

## ⚙️ What each tier can actually do

Some actions inside a feature are reserved for higher tiers. Buttons above your level show grayed out rather than hidden.

| Action | Lowest tier that can do it |
|---|---|
| View and manage your own alliances' members, gift codes, attendance, bear data, etc. | Any admin (scoped to the alliances you cover) |
| Add an alliance, export members | Server Admin |
| Transfer members | Server Admin, or an Alliance Admin who covers two or more alliances |
| Manage admins and role grants (this Permissions menu) | Global Admin |
| Self-Registration, Member Kingdoms, Player Sync, and setting a global default theme | Global Admin |
| Gift Codes: Redemption Priority, Set Test ID, Clear Redemption Cache | Global Admin |
| Maintenance: Updates, Backups, Bot Health / restart, Bot Presence, External OCR service | Global Admin |

---

## ❓ Tips & troubleshooting

**"Should this person be a Server Admin or an Alliance Admin?"**
* Use **Alliance Admin** only when you want someone limited to specific alliances, otherwise **Server Admin**. The bot warns you when switching a Server Admin down to Alliance tier narrows their access.

**"Should I add people or grant a role?"**
* Grant a role when the access belongs to a job rather than a person, such as your officers or your gift code team. Add people directly when the access is personal, and always for your own account. That way you can't lock yourself out by editing a role.

**"Someone still has access after I took their role away."**
* Role grants take a few seconds to catch up. Wait a moment and try again.

**"The person I want to hand ownership to isn't in the Transfer Owner list."**
* **Transfer Owner** only offers existing **Global Admins**. Promote them to that tier first.

**"I just added or removed an admin but nothing changed yet."**
* Admin changes take a few seconds to take effect. Give it a moment and try again. Open menus check access on every click. Someone you removed is refused at their next click, even with their menu still open.
