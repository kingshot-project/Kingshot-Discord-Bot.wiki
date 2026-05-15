🌟 Features
-----------

### 🏰 Alliances

*   Add, edit, and manage multiple alliances via the per-alliance **Alliance Hub**
*   Member operations: add (single or bulk), remove, transfer between alliances, export
*   Automatic member sync — track nickname and town center level changes over time
*   ID Channel for member self-add, or use the `/register` slash command
*   Per-alliance Channel Setup (ID, Activity Log, Sync Log)

### 🎁 Gift Codes

*   **Manual Gift Code Management:** Add, view, and delete gift codes
*   **Automatic Redemption:** Set up automatic gift code usage for alliances
*   **Gift Code Channel Monitoring:** Monitor Discord channels for new gift codes
*   **Bulk Redemption:** Redeem codes for entire alliances at once
*   **Code Validation:** Automatic validation and cleanup of expired codes

### 🔔 Notifications

*   Event reminders for Bear Trap, Viking Vengeance, Castle Battle, KvK, Caesares Fury, and more
*   Guided **Setup Wizard** for first-time configuration of all regular alliance events
*   Multiple notification times per event (default 10m/5m/at-time, or custom)
*   Live-updating Schedule Boards listing upcoming events per channel

### 📋 Attendance

*   Track event attendance per alliance
*   Per-event and per-player reports with charts
*   Export to CSV, TSV, or HTML

### 🐻 Bear Tracking

*   Upload Bear Hunt screenshots — OCR parses damage rankings automatically
*   Per-trap damage history tracking per-trap and per-player
*   Damage trend charts over time

### 🏛️ Minister Scheduling

*   Manage Construction, Research, and Training day appointments
*   View current reservations and reserve your slot
*   Archive past KvK prep weeks for reference

### 🎨 Themes

*   Customize icons, colors, and dividers across the bot
*   Global default theme with per-server theme overrides
*   Browse and apply themes from the bundled gallery

### 🔧 Permissions & Settings

*   Tiered admin system: Global, Server, and Alliance admins
*   Configure alliance control messages, sync behavior and logging

### 🛠️ Maintenance

*   **Backup System:** Encrypted database backups with personal encryption keys
*   **Bot Health:** Dashboard for API status, DB / disk / log monitoring
*   **Support Tools:** Bundle recent logs + system info into a ZIP for bug reports
*   **About / Updates:** Project links and one-click update checker

🔄 Auto-Update System
---------------------

The bot includes an automatic update system:

*   Checks for updates on startup
*   Downloads and installs updates from GitHub
*   Automatically backs up your database before updates
*   Prompts for confirmation before applying updates

To run with automatic updates (for non-interactive environments):

    python main.py --autoupdate