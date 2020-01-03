1. During setup create the local user as `localadmin`, but do not sign in to iCloud or an Apple ID.
2. Install initial OS updates
3. Bind to Active Directory
    1. Create Mobile Account: `On`
    2. Require confirmation for mobile accounts: `Off`
    3. Default shell: `/bin/zsh` (if Catalina, else leave at default)
    4. Admin: `On` for `domain admins` and `enterprise admins`.
4. Download [thepatrick.cloud.pem](https://ssl.thepatrick.cloud/thepatrick.cloud.pem) and [twopats. thepatrick.cloud.pem](https://ssl.thepatrick.cloud/twopats.thepatrick.cloud.pem), and trust them:
    1. `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain thepatrick.cloud.pem`
    2. `sudo security add-trusted-cert -d -r trustAsRoot -k /Library/Keychains/System.keychain twopats.thepatrick.cloud.pem`
5. Write `/etc/SmartcardLogin.plist`:

   ```
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
     <key>TrustedAuthorities</key>
     <array>
       <string>CFFE6507ACD4EF9E30687815942E3EDF62992342F7447C0A52D5A54EE7EC84A3</string>
       <string>726CC1484C0DCA7BA432DE01E9B5DF5149B03CC93A4174E9A8A8D84E710D8E89</string>
     </array>
     <key>AttributeMapping</key>
     <dict>
       <key>dsAttributeString</key>
       <string>dsAttrTypeStandard:AltSecurityIdentities</string>
       <key>fields</key>
       <array>
         <string>NT Principal Name</string>
       </array>
       <key>formatString</key>
       <string>Kerberos:$1</string>
     </dict>
     <key>NotEnforcedGroup</key>
     <string>NoSmartcardRequired</string>
   </dict>
   </plist>
   ```
6. Enrol in MDM
7. Logout, attach smart card, login as desired user. 
8. Grab [the panic terminal theme](https://download.panic.com/misc/Panic%20Palette.terminal.zip)
   1. Unzip and double click it to activate it
   2. Open Terminal Preferences, choose Profiles, click Panic Palette and then Default.
9. Install Homebrew
   ```
   /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

   # Save a bunch of time by letting homebrew do the hard work for us
   cd ~/Documents/Brewfiles/$(hostname)
   brew bundle install
   ```
10. Import all YubiKey GPG public keys - they'll be in `~/Documents/yubikey*.asc`
11. Run Ansible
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
12. Enable fish as the shell
   ```
   # as root:
   echo /usr/local/bin/fish >> /etc/shells

   # as the user
   chsh -s /usr/local/bin/fish
   ```
13. Start a new terminal
14. Install a version of node: `nvm i 12`
15. Install required Visual Studio Code extensions
    ```
    code-insiders --install-extension thenikso.github-plus-theme
    code-insiders --install-extension ms-vscode-remote.vscode-remote-extensionpack
    ```
16. Open Visual Studio Code, and open settings.json:
    ```
    {
      "remote.SSH.showLoginTerminal": true,
      "terminal.integrated.env.osx": {
        "SSH_AUTH_SOCK": "/Users/patrick/.gnupg/S.gpg-agent.ssh"
      },
      "editor.minimap.enabled": false,
      "editor.tabSize": 2,
      "workbench.colorTheme": "GitHub Plus",
      "window.titleBarStyle": "native",
      "window.nativeTabs": true,
      "window.doubleClickIconToClose": true,
    }
    ```
17. Add /Applications and $HOME to Dock, set to Display as Folder.
18. System Preferences Time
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
19. Finder
    1. Preferences -> New Finder windows show: $HOME
    2. Show Statusbar (`cmd + /`)
20. Dock
    1. Remove Siri, LaunchPad, Mail, Contacts, Calendar, Notes, Reminders, Maps, Photos, FaceTime, Pages, Numbers, Keynote, News, Music, Podcasts, TV, App Store, System Preferences
    2. Add Visual Studio Code, Terminal
    3. Position on Left
21. Music
    1. Sign out of iCloud account, sign as desired user.
22. Calendar
    1. Preferences -> General -> Default Calendar: Personal (on secondary iCloud account)
23. Activity Monitor
    1. Go to the menu bar, and choose View -> Dock Icon -> CPU History.
24. On Machines with less than 512GB of storage
    1. Delete GarageBand, iMove, Keynote, Numbers, Pages
