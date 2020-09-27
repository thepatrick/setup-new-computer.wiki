1. Install initial OS updates
2. Enable FileVault (System Preferences -> Security & Privacy -> FileVault -> Turn On FileVault...)
3. Set the machine hostname (in System Preferences -> Sharing -> Name)
4. Download [thepatrick.cloud.pem](https://ssl.thepatrick.cloud/thepatrick.cloud.pem) and install it. You'll need to add it to the system keychain, and mark it as trusted. (On iOS, then go to General -> About -> Certificate Trust Settings, set thepatrick.cloud Root CA to On)
5. Enrol in MDM using [My Devices](https://wilbert-syd.thepatrick.cloud/mydevices), and then add the device to the `Every Device` device group.
6. Grab [the panic terminal theme](https://download.panic.com/misc/Panic%20Palette.terminal.zip)
   1. Unzip and double click it to activate it
   2. Open Terminal Preferences, choose Profiles, click Panic Palette and then Default.
7. Install Homebrew
   ```
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
   ```
8. Wait for iCloud Drive to sync enough of Documents that `~/Documents/Brewfiles` is ready, and then
   ```
   # Save a bunch of time by letting homebrew do the hard work for us
   cd ~/Documents/Brewfiles/$(hostname)
   brew bundle install
   ```
9. Import all YubiKey GPG public keys - they'll be in `~/Documents/yubikey*.asc`
10. Run Ansible
    ```
    mkdir ~/Developer
    cd ~/Developer
    git clone https://github.com/thepatrick/inventory.git
    cd inventory
    
    # Write a file "vault_password", the value is in 1Password
    
    # Install ansible galaxy roles
    ./ansible-galaxy.sh
 
    # Run ansible. Create the "ansible-$HOSTNAME.sh" script if required.
    ./ansible-(hostname).sh
    ```
11. Enable fish as the shell
    ```
    # as root:
    echo /usr/local/bin/fish >> /etc/shells

    # as the user
    chsh -s /usr/local/bin/fish
    ```
12. Start a new terminal
13. Install a version of node: `nvm i 14`
14. Install required Visual Studio Code extensions
    ```
    code-insiders --install-extension github.github-vscode-theme
    code-insiders --install-extension ms-vscode-remote.vscode-remote-extensionpack
    ```
15. Open Visual Studio Code, and open settings.json:
    ```
    {
        "remote.SSH.showLoginTerminal": true,
        "terminal.integrated.env.osx": {
          "SSH_AUTH_SOCK": "/Users/patrick/.gnupg/S.gpg-agent.ssh"
        },
        "editor.minimap.enabled": false,
        "editor.tabSize": 2,
        "workbench.colorTheme": "GitHub Light",
        "window.nativeTabs": true,
        "window.doubleClickIconToClose": true,
        "go.formatTool": "goimports",
        "go.useLanguageServer": true,
        "C_Cpp.updateChannel": "Insiders",
        "window.titleBarStyle": "native",
        "codespaces.accountProvider": "GitHub",
        "editor.suggestSelection": "first",
    }
    ```
16. Add /Applications and $HOME to Dock, set to Display as Folder.
17. System Preferences Time
    1. Set Wallpaper
    2. Extensions -> Touch Bar -> Customize Control Strip...: Replace Siri with Lock Screen
    3. Security & Privacy -> Require Password: Immediately
    4. General -> Accent color: Graphite
    5. Apple ID -> iCloud (primary):
        1. Disable: Photos, Mail, Contacts, Calendars
        2. Turn on: iCloud Drive (including Documents & Desktop), Reminders, Safari, Notes, Siri, Keychain, Find My mac, Home
    6. Internet Accounts
       1. Add secondary iCloud account. Enable Contacts, Calendars, Reminders. Disable: Mail, Notes
       2. Get configuration profile for Email.
18. Finder
    1. Preferences -> New Finder windows show: $HOME
    2. Show Statusbar (`cmd + /`)
19. Dock
    1. Remove Siri, LaunchPad, Mail, Contacts, Calendar, Notes, Reminders, Maps, Photos, FaceTime, Pages, Numbers, Keynote, News, Music, Podcasts, TV, App Store, System Preferences
    2. Add Visual Studio Code, Terminal
    3. Position on Left
20. Music
    1. Sign out of iCloud account, sign as desired user.
21. Calendar
    1. Preferences -> General -> Default Calendar: Personal (on secondary iCloud account)
22. Activity Monitor
    1. Go to the menu bar, and choose View -> Dock Icon -> CPU History.
23. On Machines with less than 512GB of storage
    1. Delete GarageBand, iMove, Keynote, Numbers, Pages
