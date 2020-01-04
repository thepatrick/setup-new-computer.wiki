These are the steps that need to occur before logging as my active directory user.

## Easy option

1. Set the machine hostname (in System Preferences -> Sharing -> Name)
2. Join AD:
   ```
   # sudo dsconfigad -add twopats.thepatrick.cloud -username patrick
   ... enter local admin users password
   ... enter active directory password for patrick
   ```
3. Download [Setup New Computer.pkg](#) and run it.

## Manual Steps

1. Set the machine hostname (in System Preferences -> Sharing -> Name)
2. Bind to Active Directory
    1. Create Mobile Account: `On`
    2. Require confirmation for mobile accounts: `Off`
    3. Default shell: `/bin/zsh` (if Catalina, else leave at default)
    4. Admin: `On` for `domain admins` and `enterprise admins`.
3. Download [thepatrick.cloud.pem](https://ssl.thepatrick.cloud/thepatrick.cloud.pem) and [twopats. thepatrick.cloud.pem](https://ssl.thepatrick.cloud/twopats.thepatrick.cloud.pem), and trust them:
    1. `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain thepatrick.cloud.pem`
    2. `sudo security add-trusted-cert -d -r trustAsRoot -k /Library/Keychains/System.keychain twopats.thepatrick.cloud.pem`
4. Write `/etc/SmartcardLogin.plist`:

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