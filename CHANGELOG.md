## 0.7.1
> Electron v7.1.1

###### CHANGELOG
- Fix: Skype not loading.
- Fix: Issues with badges and notifications.

## 0.7.1
> Electron v7.1.1

###### CHANGELOG
- Fix: Rambox shortcuts (<kbd>Ctrl/Cmd</kbd>+<kbd>1-2-3...</kbd>) interferes with the one's in Google Chrome/Safari/Firefox.
- Fix: Tooltip for "Do Not Disturb" and Lock Rambox not showing current shortcuts.
- Shortcuts:  "Do Not Disturb" is <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd> & MacOs <kbd>Cmd</kbd> + <kbd>D</kbd> 
- Shortcuts: Lock Rambox is <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> & MacOs <kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>L</kbd> 
- Shortcuts: Search <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> & MacOs <kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>F</kbd> 
- Changed Donation link.

## 0.7.0
> Electron v7.1.1

###### CHANGELOG
- Now we fetch remotely the services allowing adding/fixing services and unread codes without releasing a new version.
- Update electron to 7.1.1.
- Change shortcuts: Now for "Do Not Disturb" is <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd> and for Lock Rambox is <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd>.
- Fix: Services are no longer focused when switching tabs.
- Fix: Cursor missing inside services.
- Fix: Fast switching with Command+1/2/3/etc. does not work (MacOs).
- Fix: Rambox doesn't restore from Tray in Linux.
- Fix: Google Voice unread count.
- Fix: Zoom strange behaviors.
- Fix: Rambox stays on the master password window.
- Changed Regex that validate URLs, now allows addresses like http://10.1.7.3 or http://10.1.7.3:3000.
- Update Slack icon fetching script.
- Fix: MS Teams blank page and unread code.
- Fix: Outlook unread code.

## 0.6.9
> Electron v4.1.4

###### CHANGELOG
- Added Amazon WorkMail.
- Fixed bug in updater.

## 0.6.8
> Electron v4.1.4

###### CHANGELOG
- Fixed #711.
- Fixed #2263.
- Fixed #2275.
- Fixed #2264.
- Fixed #2107.
- Fixed #2289.
- Fixed Gmail and Outlook unread counter.
- Fixed WhatsApp unread counter to prevent muted chats and scroll badge to be counted.

## 0.6.7
> Electron v4.1.4

###### CHANGELOG
- Added search feature (<kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd>).
- Fixed error on save preferences.
- Allow sending accept language header to websites, according to settings.
- Enable camera on Snap packages.
- Set inputType as password for Proxy password.
- Fixed #2065.
- Enable paste master password on MacOS.
- Added Google Duo.
- Display tabbar gray on Do Not Disturb enabled.
- Fixed unread bug on window closed and keep in tray.
- Fixed bug on macOS when restart app on new version.
- "No Internet" message now can be discarded.

## 0.6.6
> Electron v4.1.4

###### CHANGELOG
- Fixed minor User Agent bug to fix WhatsApp requirement.

## 0.6.5
> Electron v4.1.4

###### CHANGELOG
- Fixed navigation shortcuts.
- Added a new option in Preferences to hide apps names.
- Updated languages.
- Fixed external link opening for discord app.
- Added Google Calendar.
- Improved Gmail and Slack unread code.
- Fixed Preferences window to display all options in small resolutions.
- Fixed right-click/context menu.
- Fixed issue when adding more than 25 services.
- Updated Google Messages and Crisp URL.
- Updated Riot logo.
- Improved usage of User Agent.
- Removed Google Allo and Dasher (no longer available).
- More minor improvements.
- Fixed minor bugs.

## 0.6.4
> Electron v3.1.4

###### CHANGELOG
- Updated Electron to accomplish requirements of Slack, Threema and other apps.
- Fixed Discord unread code.

## 0.6.3
> Electron v2.0.14

###### CHANGELOG
- Bypass WhatsApp minimum requirement.
- Fixed Mattermost unread counter.
- Change Do Not Disturb icon on toggle.
- Added a new global setting to override User Agent of all services. This is in the Settings window.
- Allow video in Microsoft Teams.
- Updated languages.
- Minor improves.

## 0.6.2
> Electron v2.0.8

###### CHANGELOG
- Fixed Slack company icon.
- Change Linux category from *Utility+Office* to *Network*.
- Changed all unread to use "rambox" class.
- Fixed Mattermost, Discord, Gmail and Riot unread counter.
- Fixed issue with Gmail notifications to prevent popups opening.
- Fixed backup-restore configuration.

## 0.6.1
> Electron v2.0.8

###### CHANGELOG
- Fixed backup and restore configurations.
- Fixed context-menu.

## 0.6.0
> Electron v2.0.8

###### CHANGELOG
- Code signed.
- Fixed authentications and backup-restore configuration.
- Fixed Discord, ICQ, Ryver, Inbox and Gmail unread code.
- Security improvements.
- Added a preference to change the docking position of the service tab bar.
- Clearing password text field after inserting wrong password.
- Fixed the bug described in #1205 which states that start-minimized didn't work on (some) Linux/MacOS systems.
- New apps: Tawk.to, Android Messages, ProtonMail Onion, devRant and Reddit.
- Changed Tutanota URL.
- Changed Zinc icon.
- Rename Cisco Spark to Cisco Webex, Zoho Chat to Zoho Cliq.
- Removed Yahoo! Messenger.
- Fixed Slack stuck on login-logout.
- Updated languages.
- Disabled "send anonymous usage statistics" by default and added an option in Preferences.
- Changed the way Rambox updates.
- A LOT of code improvements.
- Improved CD (Travis & AppVeyor) for a better build.
- Fixed Donation link.
- Updated to Sencha Ext JS 5.1.1 and Sencha Cmd 6.6.0.13.
- Fixed `npm audit` conflicts.
- Use HTTPs in all links (app and repo).
- Added "Try Rambox Pro" button.

## 0.5.17
> Electron v1.8.4

###### CHANGELOG
- Added right-click/context menu.
- Added snap support.
- Fixed Allo and Google Voice unread code.
- Fixed Gmail refresh error.
- Changed VK to mobile view because of a better UI.
- Added Hangouts Chat and Messenger for Business.
- Fixed bug on moving tabs.
- Added Status Bar toggling option in menu tab.
- Updated The Lounge logo.
- Changed TeamWork URL template.
- Hide "Enable HiDPI support" option on non-Windows platforms.
- Added Donate button to tabbar.
- Fixed unread tray error.

## 0.5.16
> Electron v1.8.3

###### CHANGELOG
- Fixed Insecure Response in services by updating Electron's version.

## 0.5.15
> Electron v1.8.2

###### CHANGELOG
- Fixed WhatsApp unread counter.
- Improved Internet Connection Checker on boot.
- Added Stride. 
- Minor bugs.

## 0.5.14
> Electron v1.7.8

###### CHANGELOG
- Fixed Microsoft Teams loading problem.
- Fixed Slack Company Icon when there is no text in the tab.
- Disabled Untrusted certificates by default in Custom Services for security reasons.
- Fixed title app unread counter when activating a service with numbers in the name.
- Improved FastMail, GroupMe, Allo and RainLoop unread counter.
- Prevent show "Check for update..." from menu when `--without-update` flag is set.
- Fixed icon app in Linux.
- Fixed removing disabled service bug.
- Added unread counter to Intercom.
- Prevent title blink in ICQ.
- Added new locales to Rambox (Thank you community!).
- Added Basic Auth options to Rambox inside Preferences.
- Added Zulip. 

## 0.5.13
> Electron v1.7.8

###### CHANGELOG
- Fixed WhatsApp unread notification.
- Added Slack company icon to the tab.
- New option in Preferences to set default service to display.
- Ignore muted channels in Slack for the unread counter.
- Fixed bug in Preferences related to display and close behaviors.
- Enable hide menu bar in Linux.
- Improved tray click in Linux.
- Improved UI of Rambox Tab.
- Fixed bug on editing service.
- Improved Auth0 integration and fixed locales.
- Improved "check for updates" functionality.
- Fixed Hangouts modal video calls.
- Fixed iCloud compose a message.
- Fixed Flowdock bug on click links.
- Allow http in https services.
- Added Google Voice, Sandstorm, Gadu-Gadu, Mail.Ru and Kune.

## 0.5.12
> Electron v1.7.5

###### CHANGELOG
- Fixed Slack unread notification.
- Updated Typetalk, Teamwork and Flowdock logo.
- Updated Openmailbox URL.
- Added Google Allo service.
- New option to disable taskbar flash/bounce dock on new messages.
- Changed Facebook Pages URL to new inbox.
- Fixed scaling issue on HiDPI displays (only Windows).
- Fixed mySMS to prevent login every restart.
- Fixed Yahoo! Mail block.
- Improved pinned on the taskbar in Windows.
- Prevent to flash taskbar when Don't Disturb is ON.
- Fixed active service name in title.
- Fixed bug when want to enable Don't Disturb mode and there is a service disabled.

## 0.5.10
> Electron v1.7.4

###### CHANGELOG
- Removed mmmelon service.
- Fixed typo in Inbox note.
- Display current service in the window title.
- Fixed TweetDeck 2FA bug.
- Fixed Hangouts constant notifications.
- Prevent closing Rambox on "no internet connection" to allow the user to configure Proxy.

## 0.5.9
> Electron v1.7.1

###### CHANGELOG
- Removed warning from Gmail saying "this version of chrome is not longer supported".
- Removed Actor service (no longer available).
- Fixed/Improved system tray functionality.
- Fixed general unread counter.
- Fixed unread counter for WhatsApp.
- Fixed Pushbullet and Hootsuite login bug.
- Fixed Microsoft Teams load.
- Added "Preferences" option to the menu.
- Added Facebook Messenger for Pages, VK Messenger, Protonmail CH, Mastodon, Teamwork Chat, ClockTweets and Intercom.
- Improved design of Add Window.
- Fixed focus on <kbd>Alt</kbd> + <kbd>Tab</kbd> and click.
- Added command parameter to prevent update (`--without-update`).
- Fixed <kbd>Ctrl</kbd> + <kbd>PG_DOWN</kbd> bug.
- Fixed download link for Linux when a new version is available.
- Fixed Rambox Account synchronization bug.
- Added unread count to Ryver.
- Fixed tray double click, show/hide window and notification click.
- Added new preference "Display behavior".
- Improved Statusbar, added a new option to hide it and a button to close it manually.
- Fixed Flock unread counter.
- Added a note to Inbox to disable Hangouts.
- Fixed links in Fastmail.
- Added an option to hide tab name.
- Disabled services now are hidden (not rendered).
- Added urgent hint when receiving a message (WIN).
- Added an option to use Master Password to Lock Rambox.
- Fixed bug on deleting a service with unread messages.
- Fixed visibility of webviews in macOS and Linux.
- Fixed Terminal opening on boot for macOS.
- Multi-language support.

## 0.5.3
> Electron v1.4.15

###### CHANGELOG
- Fixed bugs on login in and using Facebook with Auth0.
- Fixed bug on loading app.

## 0.5.2
> Electron v1.4.15

###### CHANGELOG
- Fixed Certification Warning and changed to less intrusive way.
- Changed synchronization using Auth0 to store user configuration instead of Firebase. User have to backup and restore the configuration manually.
- Start Hangouts and Slack video/calls inside Rambox.
- Open Rambox on Notification click.
- Fixed TweetDeck Two-Factor-Authentication flow.
- Added unread code for GroupMe.
- Fixed constant notifications in Hangouts and Inbox.
- Saved zoomLevel in service settings to be more stable.
- Fixed Telegram flapping badge.
- Added Zyptonite, LinkedIn, The Lounge, Kezmo, Microsoft Teams, Xing and Facebook Workplace.
- Added clicking the service icon in the Service List to show the service tab.
- Added Riot Custom Server option.
- Fixed Google Drive as a Custom Service.
- Added Unread code to Yandex Mail.
- Adds an option to control the behavior on closing the main window.
- Fixed Lock screen vulnerability.
- Fixed closing window in Linux bug.
- Fixed KiwiIRC unread code.
- Added option to include the unread count of each service in the global counter.
- Added option to avoid displaying unread count for each service.
- Improved scrolling top tabs.
- Fixed bug in Linux on Alt+Shift.
- Fixed autostart Rambox in Mac preventing terminal opening.
- Fixed Ctrl+Tab cycling.
- Fixed Preferences save bug.
- Avoid unread counting muted chats in Telegram and WhatsApp.
- Fixed minor bugs.

## 0.4.5
> Electron v1.4.7

###### CHANGELOG

- Fixed Certification Warning. (#460)

## 0.4.4
> Electron v1.4.1

###### CHANGELOG

- Fixed Login to use Rambox Account synchronization.
- Improved Master Password window.
- Fixed bug related to unread count on Enable/Disable services.
- New Loading Screen.
- Added Help->Tools menu to clear cache and local storage.
- Donation via BountySource.
- Fixed White page bug by disabling Hardware Acceleration in Preferences (Linux).
- Improve load speed.
- Added new services
   - Smooch
   - Crisp
   - Flock
   - Openmailbox
   - Typetalk
   - Drift
   - mmmelon
   - Cisco Spark
   - Fleep
   - Socialcast
   - Actor
   - Riot
   - Pushbullet
   - Movim
   - Kaiwa
- Fixed start minimized bug on macOS.
- Fixed window size bug on system tray double click.
- Added shortcuts (<kbd>Ctrl</kbd>+<kbd>PG_UP</kbd> and <kbd>Ctrl</kbd>+<kbd>PG_DOWN</kbd>).
- Fixed bug on switching services with shortcuts.
- Improved Firebase synchronization.
- Added menu (*View->Reload current Service*) and shortcut (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>) to reload current service .
- Fixed HipChat login and session bug.
- Fixed Mattermost unread count for group channels.
- Fixed minor bugs and code enhancements.
- UI enhancements.

## 0.4.2
> Electron v1.3.5

###### CHANGELOG

- Master Password to block opening Rambox.
- Proxy.
- Windows badge in taskbar.
- White page bug.
- Improve load speed.
- Added new services
   - Zimbra
   - Hootsuite
   - Amium
   - RainLoop
   - iCloud Mail
   - IRCCloud
   - AIM
   - Kiwi IRC
   - Ryver
   - Aol
   - Yandex Mail
   - Glip
- Enable/Disable services.
- Enhance zooming with shortcuts (<kbd>Ctrl</kbd><kbd>+</kbd>, <kbd>Ctrl</kbd> <kbd>-</kbd> and <kbd>Ctrl</kbd><kbd>MouseWheel</kbd>).
- Mouse back button support. ![win]
- Added Outlook and Inbox Desktop Notifications.
- Fixed icon dock size in Mac.
- Fixed Slack unread badge.
- Allow popups in WebViews.
- Added "Show System Tray indicator on unread messages" preference.
- Open Hangouts attachments.
- Switch from double click to right click in service tab to open menu.
- Persistent Don't Disturb.
- Paste without formatting option in Menu.
- Fixed focus bug on switching services.
- Fixed application name in Windows Task Manager.
- Fixed icon size on Windows Volume Mixer.
- Fixed Fedora bug on install AppImages.
- Allow keep session alive in Wire.
- Added RPM build outputs.
- Fixed HipChat initial page.
- Fixed Gmail, Gitter, Telegram, Outlook, Discord, Messenger and Hangouts unread badges.
- Added [Tooltip.io](https://tooltip.io/) to communicate with users in-app.
- Fixed bugs and enhance functionalities.

## 0.4.1
> Electron v1.3.1

###### CHANGELOG

- Fixed links, images and attachments in Skype (read more [here](https://github.com/saenzramiro/rambox/wiki/Skype)).
- Added new services
   - Zoho Email
   - Zoho Chat
   - Roundcube
   - Horde
   - SquirrelMail
- Fixed Steam Chat badge.
- Fixed HipChat.
- Fixed TweetDeck.
- Fixed Gitter.
- Edit Services name on grid row by double click.
- Group services in two groups, left and right.
- Persistent Lock, on restart app keeps locked.
- Ask for password twice on Lock to confirm.
- Added **Offline** feature to each service by double click on the tab.
- Added **Preferences** menu, to configure Rambox.
   - Start Minimized.
   - Auto Hide menu bar.
   - Show in Taskbar.
   - Keep Rambox in taskbar when close it.
   - Start automatically on system startup.
- Improved Auto Update. Only Windows will have autoupdate, Mac and Linux have to download the new version manually but they will be notice.
- Added **Check for update...*.
- Fixed Slack Notifications.
- Fixed Login bugs.
- Added the possibility to Inject Custom JS Code to any service. 
- Fixed code injection.
- Fixed Linux icon.
- Fixed Linux tray icon.
- Added **Trust invalid authority certificates** option for Custom Services, to allow Self Signed Certificates.
- Allow only single instance for Rambox, preventing have multiples Rambox opened.
- Added keyboard shortcuts for Don't Disturb (<kbd>F1</kbd>) and Lock (<kbd>F2</kbd>).
- Added Auth0 SSO Rambox logins for Twitter, Facebook and Github.
- And more minor bugs!

## 0.4.0
> Electron v1.2.6

###### CHANGELOG

- Added Audio support to Skype (read more [here](https://github.com/saenzramiro/rambox/wiki/Skype)).
- Improvement syncronization with Firebase. No needs to clear your current services to start using it.
- Fixed Open several tabs on click URL.
- Added new services
   - mysms
   - ICQ
   - TweetDeck
   - Zinc
   - FreeNode
   - MightyText
- Fixed bugs for editing services.
- Moved option for *Adding Custom Service* to inside the list of services.
- Added Reload and Open Dev Tools feature to each service by double click on the tab.
- Fixed About Rambox.
- Improved launch speed of the app.
- New Save Window State feature.
- Fixed blank flickering in some services.
- Improved loading speed for services.
- Added Keyboard Shortcuts (<kbd>Ctrl</kbd> + <kbd>Tab</kbd> and <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd>) to navegate between tabs.
- Added notes for services in Add new Service dialog if needs to clarify something.
- Added descriptions to services, to help user know about each service.
- Added Donate, Facebook, Twitter and Github buttons.
- Better load spinner on launch.
- Google Analytics integration (To know how many users are using the app, what services, don't disturb and lock
options. That's all, don't freak out!).
- Added new notification feature to notify user when is a new version available to download it manually.
- And more bugs!


## 0.3.0
> Electron v1.2.5

###### CHANGELOG

- Sync configuration using Firebase.
- Don't DIsturb mode.
- Lock Rambox mode.
- Added new services
   - Dasher
   - DingTalk
   - FlowDock
   - Mattermost
   - Voxer
   - Yahoo! Messenger
- Fixed some bugs.
- Fixed #4 .


## 0.2.4
> Electron v1.2.4

###### CHANGELOG

- Improved regex for detect new messages.
- Added new services
   - Office 365
   - Yahoo! Mail
   - Missive
   - Rocket Chat
   - Wire
   - Sync
   - BearyChat

## 0.2.3
> Electron v1.2.4

###### CHANGELOG

- Updated to Electron v1.2.4
- Fixed #1 
- Fixed #2 

## 0.2.2
> Electron v1.2.2

###### CHANGELOG

- Updated to Electron v1.2.2.
- Added Outlook service.

## 0.2.1
> Electron v1.1.1

###### CHANGELOG

- Updated to Electron v1.1.1.
- Added Auto Update functionality.

## 0.2.0
> Electron v1.1.0

###### CHANGELOG

- Changed base color of the default theme.
- Added new logo by Andriy Yurchenko.
- Autofocus on tab change.
- Shortcuts to switch services.
- Added new email services (Outlook, ProtonMail, TutaNota and Hushmail).
- Option to add custom service.
- Tray icon for unread messaging.
- Menu bar.
- Deployment requirements.
- Improvements in UI and functionality.

## 0.1.0
> Electron v0.37.8

First release for this awesome app.

[win]: <https://i-msdn.sec.s-msft.com/dynimg/IC721376.jpeg> "Windows"
[linux]: <https://reference.digilentinc.com/_media/reference/software/linux-icon.png> "Linux"
[osx]: <http://www.datapro.net/images/AppleLogo.jpg> "macOS"