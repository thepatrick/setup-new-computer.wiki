These are the steps that need to occur before logging as my active directory user.

## Easy option

1. Install initial OS updates
2. Enable FileVault (System Preferences -> Security & Privacy -> FileVault -> Turn On FileVault...)
3. Set the machine hostname (in System Preferences -> Sharing -> Name)
4. Join AD:
   ```
   # sudo dsconfigad -add twopats.thepatrick.cloud -username patrick
   ... enter local admin users password
   ... enter active directory password for patrick
   ```
5. Download [Setup New Computer.pkg](https://github.com/thepatrick/setup-new-computer/releases) and run it.

## Manual Steps

If the download does not work, then this replicates what the installer does:

1. After binding to Active Directory, open Directory Utility and edit the Active Directory settings:
    1. Create Mobile Account: `On`
    2. Require confirmation for mobile accounts: `Off`
    3. Default shell: `/bin/zsh` (if Catalina, else leave at default)
    4. Admin: `On` for `TWOPATS\Mac-LocalAdmin` only
2. Download [thepatrick.cloud.pem](https://ssl.thepatrick.cloud/thepatrick.cloud.pem) and [twopats. thepatrick.cloud.pem](https://ssl.thepatrick.cloud/twopats.thepatrick.cloud.pem), and trust them:
    1. `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain thepatrick.cloud.pem`
    2. `sudo security add-trusted-cert -d -r trustAsRoot -k /Library/Keychains/System.keychain twopats.thepatrick.cloud.pem`
3. Write `/etc/SmartcardLogin.plist`:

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
4. Disable Filevault AutoLogin (otherwise on boot the smart card will be skipped!)
   ```
   # defaults write /Library/Preferences/com.apple.loginwindow DisableFDEAutoLogin -bool YES
   ```
