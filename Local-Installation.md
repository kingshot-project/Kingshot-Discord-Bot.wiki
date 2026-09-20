## 🚀 Local Installation

### Option 1: Windows-Only AutoRun Method

If you intend to run the bot on Windows, `ikketim` has developed a batch script that you can use simple by double-clicking on it. It will open a command prompt window and guide you through the installation, or otherwise start the bot if it's already installed.

To use this method, just download the [windowsAutoRun.bat](https://github.com/kingshot-project/Kingshot-Discord-Bot/blob/main/install/windowsAutoRun.bat) script, put it into the folder where you want the bot installed, and double-click on it, then follow the instructions on the screen. You should enter `2` for Kingshot when prompted which game you'd like to install the bot for, and enter the bot token .

### Option 2: Standard Install (Windows/Linux)

Those not running the bot on Windows should use the following installation method:

1. **Download the Bot files from Github, for example with [git](https://git-scm.com/downloads):**
   ```bash
   git clone https://github.com/justncodes/Kingshot-Discord-Bot.git
   cd Kingshot-Discord-Bot
   ```
   If you downloaded the bot files as a .zip archive, make sure to extract them once downloaded.

2. **Install Bot Token:**
    Place the `bot_token.txt` file that you saved during the steps above into the Kingshot-Discord-Bot directory that your bot files are located in. If you don't, the bot will prompt you for the token during first start.
  
3. **Start the Bot:**
   Run the bot using Python from the command line. The bot will automatically install required dependencies when you first run it:
   ```bash
   python main.py
   ```

    * If you intend to run the bot headless (as a service), you can add the `--autoupdate` argument to skip the update prompt on restart:
  
   ```bash
   python main.py --autoupdate
   ```

4. **Initial Setup:**
    *   Run `/settings` for the bot in Discord for the first time to configure yourself as the global admin.
    *   Run `/settings` again afterwards to access the bot menu and configure it.

### Upgrading from previous versions

If you're using a previous version, **you only need to restart the bot** and accept the prompt asking you whether you want to update. The update should be seamless. If you prefer to skip the prompt, run the bot with the `--autoupdate` argument shown in the installation steps above.

## 🚩 Optional Flags

The bot has many custom flags you can add to the startup command, refer to [this list](https://github.com/kingshot-project/Kingshot-Discord-Bot/wiki/Optional-Flags) to use them correctly.