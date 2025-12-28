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
