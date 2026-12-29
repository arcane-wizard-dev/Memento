**v2.59 (2026-12-29)**
- Added: Chat commands to open the debug history (log), show version information (version), and check the active profile (profile)
- Requires Arcane Wizard: Library revision 11 or later

**v2.58 (2026-12-23)**
- Added: TOC version for patch 1.60.2 [forever]

**v2.57 (2026-12-17)**
- Added: TOC version for patch 12.2.0 [retail]

**v2.56 (2026-12-13)**
- Added: More questions and answers in the in-game help window
- Updated: deDE, enUS, ruRU localizations

**v2.55 (2026-12-07)**
- Changed: Chat commands now ignore capitalization

**v2.54 (2026-12-02)**
- Changed: The addon no longer loads in Talebound
- Removed: TOC version for patch 12.1.5 [retail]

**v2.53 (2026-11-28)**
- Added: View and copy the last 250 debug messages from the addon settings, even after a reload or logout
- Fixed: Death screenshots are limited to one every 10 seconds to prevent duplicates
- Requires Arcane Wizard: Library revision 9 or later

**v2.53-alpha.1 (2026-11-25)**
- Changed: HDR is restored one second after the last screenshot [forever]

**v2.52 (2026-11-25)**
- Added: In-game help answers common questions and explains each chat command. Open it from the addon settings or type the addon's slash command followed by 'help'
- Requires Arcane Wizard: Library revision 8 or later

**v2.51 (2026-11-23)**
- Added: Option to temporarily disable HDR for manual and automatic screenshots

**v2.51-alpha.1 (2026-11-20)**
- Added: Option to temporarily disable HDR for manual and automatic screenshots

**v2.50 (2026-11-17)**
- Added: A help command lists available slash commands, and unknown commands show a hint in chat
- Requires Arcane Wizard: Library revision 6 or later

**v2.49 (2026-11-14)**
- Minor code adjustments

**v2.48 (2026-11-10)**
- Changed: Reworked the options menu to prevent errors in Blizzard's settings and added a button to restore default values
- Removed: Addon options from Blizzard's settings search
- Requires Arcane Wizard: Library revision 5 or later

**v2.47 (2026-11-08)**
- Added: Chat notifications for manual screenshots
- Added: Options to hide the screenshot button's border and background and lock its position
- Fixed: The PvP victory filter now checks the player's match team [forever] [retail]
- Minor code adjustments
- Removed obsolete code for better maintainability

**v2.46 (2026-11-08)**
- Fixed: Renown events for invalid factions could trigger screenshots

**v2.45 (2026-11-06)**
- Changed: The Basic debug level now shows important messages, while Advanced also includes technical details
- Updated: deDE, enUS, ruRU localizations
- Removed obsolete code for better maintainability

**v2.44 (2026-11-05)**
- Changed: Debug messages are now converted and formatted only when debug mode is enabled
- Requires Arcane Wizard: Library revision 4 or later

**v2.43 (2026-11-03)**
- Changed: The debug mode option now combines an enable checkbox with a Basic or Advanced level selector
- Updated: deDE, enUS, ruRU localizations
- Minor code adjustments

**v2.42 (2026-11-01)**
- Added: Manual screenshots with a movable button, a key binding configurable in the addon settings, optional countdown and capture notice
- Changed: The TOC no longer restricts loading by game type
- Requires Arcane Wizard: Library revision 3 or later
- Minor code adjustments

**v2.41 (2026-11-01)**
- Changed: Grouped related settings in the options menu and added individual choices for supported area types
- Changed: Areas count as visited when Memento requests a screenshot
- Changed: Limited loading to Retail, Forever, Classic, and Talebound
- Updated: deDE, enUS, ruRU localizations
- Fixed: Housing neighborhoods were not recognized by the 'New area' event [retail]
- Fixed: Visited areas were lost after a reload or logout
- Requires Arcane Wizard: Library revision 2 or later
- Minor code adjustments

**v2.40 (2026-10-29)**
- Added: TOC version for patch 12.1.7 [retail]
- Updated: Addon description
- Removed: TOC version for patch 12.1.0 [retail]

**v2.39 (2026-10-28)**
- Added: Startup check for the minimum required Library revision
- Added: New event 'New area entered' - A screenshot can now be taken automatically when a character first enters an open-world zone or instance, with a choice of zones, instances or both
- Updated: deDE, enUS, ruRU localizations
- Updated: Addon description
- Fixed: Playtime for the current level now resets when leveling up even if level-up screenshots are disabled
- Minor code adjustments

**v2.38 (2026-10-21)**
- Added: Options to choose the screenshot file format and JPEG quality
- Changed: Regrouped screenshot events in the options menu

**v2.37 (2026-10-16)**
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.36 (2026-10-14)**
- Fixed: Repeated error messages for missing translations

**v2.35 (2026-10-12)**
- Refactoring of the addon structure and source code

**v2.34 (2026-10-10)**
- Added: New event 'Reputation rank increased' - A screenshot can now be taken automatically when a reputation, friendship, or renown rank increases

**v2.33 (2026-10-09)**
- Added: Option to hide the notification box in screenshots taken without the user interface
- Added: Option to choose the timestamp format for chat notifications and the screenshot notification box
- Added: ruRU localization
- Changed: Level-up notifications display the level without a hyperlink [mists of pandaria - classic] [forever] [retail]
- Updated: Compatibility with the beta client [forever]
- Minor code adjustments

**v2.32 (2026-10-03)**
- Added: New event 'World boss defeated' - A screenshot can now be taken automatically when a world boss is defeated [retail]
- Added: New event 'Traveler's Log activity completed' - A screenshot can now be taken automatically when a Traveler's Log activity is completed [retail]
- Changed: Reordered options and separated subsections within option groups with horizontal lines
- Updated: Logo
- Updated: Compatibility with the beta client [forever]

**v2.31 (2026-09-27)**
- Changed: Level-up notifications show the previous level's playtime once on a separate line
- Updated: Compatibility with the beta client [forever]
- Updated: deDE, enUS localizations
- Minor code adjustments

**v2.30 (2026-09-24)**
- Updated: Compatibility with the beta client [forever]
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.29 (2026-09-22)**
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility
- Minor code adjustments

**v2.28 (2026-09-18)**
- Added: Support for 'Forever'
- Changed: Character profiles now use GUIDs
- Changed: Addon initialization stops if the player identity is unavailable

**v2.27 (2026-09-13)**
- Updated: GitHub links following the organization rename to 'arcane-wizard-dev'

**v2.26 (2026-09-06)**
- Added: TOC version for patch 12.1.5 [retail]

**v2.25 (2026-08-30)**
- Minor code adjustments

**v2.24 (2026-08-18)**
- Added: Changelog window available from the options menu
- Added: Changelog window available through the 'changelog' slash command
- Removed: Version notice chat messages
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.23 (2026-08-14)**
- Removed: TOC version for patch 12.0.7 [retail]

**v2.22 (2026-08-04)**
- Minor code adjustments

**v2.21 (2026-07-31)**
- Changed: Playtime data is now requested only when at least one playtime output is enabled
- Updated: deDE, enUS localizations
- Minor code adjustments

**v2.20 (2026-07-28)**
- Added: TOC version for patch 1.15.9 [classic]
- Added: New event 'Special Loot' - A screenshot can now be taken automatically when selected types of special loot are received
- Removed: TOC version for patch 1.15.8 [classic]
- Minor code adjustments
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.19 (2026-07-26)**
- Added: Configurable sound effects can now be played after a screenshot has been taken

**v2.18 (2026-07-21)**
- Updated: deDE, enUS localizations

**v2.17 (2026-07-18)**
- Minor code adjustments

**v2.16 (2026-07-12)**
- Added: Wago project page button
- Removed: TOC version for patch 5.5.3 [mists of pandaria - classic]
- Removed: TOC version for patch 2.5.5 [burning crusade - classic anniversary edition]

**v2.15 (2026-07-09)**
- Minor code adjustments

**v2.14 (2026-07-06)**
- Added: The time played on the current level can now be shown for all screenshot events
- Added: The time played on the previous level can now be shown in level-up screenshot notifications
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.13 (2026-07-04)**
- Added: TOC version for patch 12.1.0 [retail]
- Added: TOC version for patch 2.5.6 [burning crusade - classic anniversary edition]
- Removed: TOC version for patch 12.0.5 [retail]
- Minor code adjustments

**v2.12 (2026-06-26)**
- Minor code adjustments

**v2.11 (2026-06-19)**
- Minor code adjustments

**v2.10 (2026-06-16)**
- Minor code adjustments

**v2.9 (2026-06-14)**
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.8 (2026-06-07)**
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.7 (2026-06-01)**
- Adapted to the latest version of Arcane Wizard: Library to ensure full compatibility

**v2.6 (2026-05-30)**
- Added: Profile settings with account profile and character profile selection
- Changed: Brawls are checked before battlegrounds when handling PvP match completion [retail]
- Updated: deDE, enUS localization
- Minor code adjustments

**v2.5 (2026-05-26)**
- Minor code adjustments

**v2.4 (2026-05-24)**
- Added: TOC version for patch 12.0.7 [retail]

**v2.3 (2026-05-10)**
- Added: TOC version for patch 5.5.4 [mists of pandaria - classic]
- Removed: TOC version for patch 12.0.1 [retail]

**v2.2 (2026-04-29)**
- Updated: deDE, enUS localization
- Minor code adjustments

**v2.1 (2026-04-28)**
- Fixed: If a achievement is made during the loading screen, an error message appears and the screenshot is not taken

**v2.0 (2026-04-27)**
- Added: Required dependency 'Arcane Wizard: Library'
- Changed: License
- Updated: Addon description
- Removed: ruRU localization
- Removed: Embedded library 'Ace3'
- Refactoring of the addon structure and source code

**v2.0-alpha.4 (2026-04-27)**
- Added: Required dependency 'Arcane Wizard: Library'
- Changed: License
- Updated: Addon description
- Removed: ruRU localization
- Removed: Embedded library 'Ace3'
- Refactoring of the addon structure and source code

**v2.0-alpha.3 (2026-04-26)**
- Added: Required dependency 'Arcane Wizard: Library'
- Changed: License
- Updated: Addon description
- Removed: ruRU localization
- Refactoring of the addon structure and source code

**v2.0-alpha.2 (2026-04-26)**
- Added: Required dependency 'Arcane Wizard: Library'
- Changed: License
- Updated: Addon description
- Removed: ruRU localization
- Refactoring of the addon structure and source code

**v2.0-alpha.1 (2026-04-25)**
- Added: Required dependency 'Arcane Wizard: Library'
- Changed: License
- Updated: Addon description
- Removed: ruRU localization
- Refactoring of the addon structure and source code

**v1.86 (2026-03-26)**
- Fixed: The options for the boss fight were no longer displayed [classic] [burning crusade - classic anniversary edition] [mists of pandaria - classic]

**v1.85 (2026-03-15)**
- Added: TOC version for patch 12.0.5 [retail]
- Added: When a screenshot is taken, the current timestamp can also be displayed in the chat

**v1.84 (2026-03-07)**
- Updated: deDE localization
- Fixed: Opening the option window via the command line

**v1.83 (2026-03-07)**
- Added: New event 'New Housing Item' - A screenshot can now be taken automatically when you get a new housing item [retail]
- Updated: Embedded library 'Ace3' (r1390)

**v1.82 (2026-02-27)**
- Updated: License

**v1.81 (2026-02-17)**
- Removed: TOC version for patch 12.0.0 [retail]

**v1.80 (2026-02-12)**
- Updated: deDE, enUS, ruRU localization

**v1.79 (2026-02-09)**
- Added: New event 'Completion Mythic+ Dungeons' - A screenshot can now be taken automatically when you complete a Mythic+ Dungeon [retail]

**v1.78 (2026-02-08)**
- Added: New event 'New Pet' - A screenshot can now be taken automatically when you get a new or owned pet [mists of pandaria - classic] [retail]
- Added: New event 'New Mount' - A screenshot can now be taken automatically when you get a new mount [mists of pandaria - classic] [retail]
- Added: New event 'New Toy' - A screenshot can now be taken automatically when you get a new toy [mists of pandaria - classic] [retail]
- Added: New event 'New Recipe' - A screenshot can now be taken automatically when you get a new recipe
- Added: New event 'Regular Interval' - A screenshot can now be taken automatically after a specified time interval

**v1.77 (2026-02-03)**
- Changed: The event for checking the login has been changed so that reloads are no longer detected as logins (#5)

**v1.76 (2026-01-24)**
- Removed: TOC version for patch 11.2.7 [retail]

**v1.75 (2026-01-21)**
- Minor code adjustments

**v1.74 (2026-01-15)**
- Minor code adjustments

**v1.73 (2026-01-12)**
- Minor code adjustments

**v1.72 (2026-01-11)**
- Added: Support for 'Burning Crusade - Classic Anniversary Edition'
- Minor code adjustments

**v1.71 (2026-01-04)**
- Changed: A screenshot is now also taken if it is a 'Rated Battleground Blitz' (#4) [retail]

**v1.70 (2025-12-18)**
- Added: TOC version for patch 12.0.1 [retail]
- Updated: Embedded library 'Ace3' (r1377)
- Updated: Embedded library 'AceGUI-3.0: SFX Widgets' (1.3.20)
- Removed: TOC version for patch 5.5.2 [mists of pandaria - classic]
- Removed: TOC version for patch 11.2.5 [retail]

**v1.69 (2025-11-23)**
- Added: TOC version for patch 5.5.3 [mists of pandaria - classic]
- Added: TOC version for patch 12.0.0 [retail]
- Removed: TOC version for patch 5.5.1 [mists of pandaria - classic]
- Minor code adjustments

**v1.68 (2025-10-28)**
- Added: TOC version for patch 1.15.8 [classic]
- Added: TOC version for patch 5.5.2 [mists of pandaria - classic]
- Added: TOC version for patch 11.2.7 [retail]
- Removed: TOC version for patch 1.15.7 [classic]

**v1.67 (2025-10-10)**
- Removed: TOC version for patch 11.2.0 [retail]

**v1.66 (2025-10-04)**
- Removed: TOC version for patch 5.5.0 [mists of pandaria - classic]

**v1.65 (2025-09-21)**
- Minor code adjustments

**v1.64 (2025-09-07)**
- Changed: Output of debug messages

**v1.63 (2025-09-02)**
- Added: TOC version for patch 5.5.1 [mists of pandaria - classic]

**v1.62 (2025-08-26)**
- Minor code adjustments

**v1.61 (2025-08-17)**
- Added: TOC version for patch 11.2.5 [retail]
- Fixed: Error message when calling up the message box for the GitHub URL

**v1.60 (2025-08-09)**
- Removed: TOC version for patch 11.1.7 [retail]

**v1.59 (2025-08-02)**
- Minor code adjustments

**v1.58 (2025-07-22)**
- Updated: deDE, enUS, ruRU localization (#2 - Thanks to Hollicsh)
- Removed: The screenshot statistics

**v1.57 (2025-07-15)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.56 (2025-07-10)**
- Added: TOC version for patch 11.2.0 [retail]
- Deprecated: The screenshot statistics

**v1.55 (2025-07-06)**
- Removed: Support for 'Cataclysm - Classic'
- Deprecated: The screenshot statistics

**v1.54 (2025-07-01)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.53 (2025-06-29)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.52 (2025-06-26)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.51 (2025-06-24)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.50 (2025-06-22)**
- Added: Support for 'Mists of Pandaria - Classic'
- Deprecated: The screenshot statistics

**v1.49 (2025-06-18)**
- Removed: TOC version for patch 11.1.5 [retail]
- Deprecated: The screenshot statistics

**v1.48 (2025-06-07)**
- Deprecated: The screenshot statistics
- Minor code adjustments

**v1.47 (2025-06-02)**
- Added: TOC version for patch 11.1.7 [retail]
- Minor code adjustments

**v1.46 (2025-05-30)**
- Minor code adjustments

**v1.45 (2025-05-28)**
- Updated: ruRU localization (#1 - Thanks to Hollicsh)

**v1.44 (2025-05-25)**
- Changed: New addon logo
- Changed: The version number scheme has been changed
- Updated: deDE, enUS, ruRU localization
- Minor code adjustments

**v1.44-alpha.2 (2025-05-25)**
- Changed: New addon logo
- Changed: The version number scheme has been changed
- Updated: deDE, enUS, ruRU localization
- Minor code adjustments

**v1.44-alpha.1 (2025-05-25)**
- Changed: New addon logo
- Changed: The version number scheme has been changed

**v43 (2025-05-11)**
- Changed: The version number scheme has been changed
- Refactoring of the addon structure and source code

**v43-alpha.1 (2025-05-11)**
- Changed: The version number scheme has been changed
- Refactoring of the addon structure and source code

**2.5.1 (2025-04-24)**
- Fixed: If the user interface was hidden, the small success notification was not fully displayed

**2.5.0 (2025-04-23)**
- Added: ruRU localization (Thanks to Hubbotu)
- Removed: TOC version for patch 11.1.0 [retail]

**2.4.2 (2025-04-17)**
- Removed: TOC version for patch 1.15.6 [classic]

**2.4.1 (2025-04-13)**
- Minor code adjustments

**2.4.0 (2025-04-11)**
- Added: When a screenshot is taken, the current class and total time played can also be displayed in the chat
- Fixed: The time delay for the event 'Achievement criteria earned' was not taken into account

**2.3.12 (2025-04-06)**
- Added: TOC version for patch 1.15.7 [classic]
- Added: TOC version for patch 11.1.5 [retail]

**2.3.11 (2025-03-30)**
- Updated: deDE localization

**2.3.10 (2025-03-22)**
- Minor code adjustments

**2.3.9 (2025-03-21)**
- Minor code adjustments

**2.3.8 (2025-02-27)**
- Removed: TOC version for patch 11.0.7 [retail]

**2.3.7 (2025-02-19)**
- Removed: TOC version for patch 1.15.5 [classic]
- Removed: TOC version for patch 4.4.1 [cataclysm - classic]

**2.3.6 (2025-01-28)**
- Added: TOC version for patch 1.15.6 [classic]
- Added: TOC version for patch 4.4.2 [cataclysm - classic]
- Minor code adjustments

**2.3.5 (2025-01-26)**
- Added: TOC version for patch 11.1.0 [retail]
- Updated: License

**2.3.4 (2025-01-12)**
- Minor code adjustments

**2.3.3 (2024-12-26)**
- Changed: For the 'Battleground completed' event, you can now decide whether the screenshots should only be taken in the event of a victory
- Changed: For the 'Brawl completed' event, you can now decide whether the screenshots should only be taken in the event of a victory

**2.3.2 (2024-12-17)**
- Updated: TOC version for patch 11.0.7 [retail]

**2.3.1 (2024-12-01)**
- Fixed: The statistic for the event 'Guild achievement' was not recorded correctly

**2.3.0 (2024-11-23)**
- Added: New event 'Brawl completed' - An automatic screenshot can now be taken when you have completed a brawl
- Changed: Debug mode extended by additional checks
- Updated: deDE, enUS localization

**2.2.5 (2024-11-20)**
- Changed: Small logo / icon modifications
- Updated: TOC version for patch 1.15.5 [classic]

**2.2.4 (2024-11-10)**
- Changed: For the 'Player death' event, you can now decide whether the screenshots should only be taken inside or outside of an instance (or still everywhere)

**2.2.3 (2024-10-30)**
- Updated: TOC version for patch 4.4.1 [cataclysm - classic]

**2.2.2 (2024-10-23)**
- Updated: TOC version for patch 11.0.5 [retail]

**2.2.1 (2024-10-20)**
- Updated: deDE, enUS localization
- Minor code adjustments

**2.2.0 (2024-10-20)**
- Added: New option category 'Player vs. Player'
- Added: New event 'Arena completed' - An automatic screenshot can now be taken when you have completed an arena
- Added: New event 'Battleground completed' - An automatic screenshot can now be taken when you have completed a battleground
- Added: Options and statistics can be reseted
- Updated: deDE, enUS localization
- Minor code adjustments

**2.2.0-3-alpha (2024-10-19)**
- Added: New option category 'Player vs. Player'
- Added: New event 'Arena completed' - An automatic screenshot can now be taken when you have completed an arena
- Added: New event 'Battleground completed' - An automatic screenshot can now be taken when you have completed a battleground
- Updated: deDE, enUS localization
- Minor code adjustments

**2.2.0-2-alpha (2024-10-19)**
- Added: New option category 'Player vs. Player'
- Added: New event 'Arena completed' - An automatic screenshot can now be taken when you have completed an arena
- Added: New event 'Battleground completed' - An automatic screenshot can now be taken when you have completed a battleground
- Updated: deDE, enUS localization
- Minor code adjustments

**2.2.0-1-alpha (2024-10-17)**
- Added: New option category 'Player vs. Player'
- Added: New event 'Arena completed' - An automatic screenshot can now be taken when you have completed an arena
- Added: New event 'Battleground completed' - An automatic screenshot can now be taken when you have completed a battleground
- Updated: deDE, enUS localization
- Minor code adjustments

**2.1.1 (2024-10-11)**
- Changed: Chat messages for different screenshot events
- Updated: deDE, enUS localization

**2.1.0 (2024-10-10)**
- Added: New event 'Achievement criteria earned' - An automatic screenshot can now be taken when you have earned an achievement criteria
- Changed: In the statistics overview, victories and wipes in boss fights are displayed separately
- Updated: deDE, enUS localization

**2.0.0 (2024-10-03)**
- Added: The statistical overview is now available in the addon options
- Updated: deDE, enUS localization
- Refactoring of the addon structure and source code

**1.6.0 (2024-09-29)**
- Added: The user interface can be automatically hidden for the screenshot and a small success notification is displayed instead (Note: The user interface cannot be hidden automatically during a combat and in this case, the screenshot is taken with the user interface)

**1.5.0 (2024-09-28)**
- Changed: Redesigned the structure of the addon options so that events can be found more quickly
- Minor code adjustments

**1.4.3 (2024-09-25)**
- Updated: TOC version for patch 1.15.4 [classic]

**1.4.2 (2024-09-22)**
- Updated: deDE, enUS localization

**1.4.1 (2024-09-21)**
- Fixed: It was no longer possible to create a screenshot for achievements

**1.4.0 (2024-09-21)**
- Added: New event 'Boss wipe' - An automatic screenshot can now be taken when you have wiped (Dungeon, Raid or Scenario)
- Minor code adjustments

**1.3.1 (2024-09-20)**
- Fixed: Databasename in TOC

**1.3.0 (2024-09-20)**
- Added: New event 'Boss killing' - An automatic screenshot can now be taken when you have killed a boss (Dungeon, Raid or Scenario)
- Added: New event 'Player login' - An automatic screenshot can now be taken when you have logged in

**1.2.1 (2024-09-17)**
- Changed: The events 'Personal achievement' and 'Guild achievement' are now also supported in 'Cataclysm Classic'
- Updated: deDE localization

**1.2.0 (2024-09-16)**
- Added: New event 'Duel finished' - An automatic screenshot can now be taken when the player has finished a duel
- Added: Small statistical overview that is posted in the chat during login and shows how many screenshots have already been created by Memento
- Added: Profile support
- Changed: Layout of the options
- Updated: deDE, enUS localization
- Minor code adjustments

**1.1.1 (2024-09-13)**
- Removed: Language support for debug mode
- Minor code adjustments

**1.1.0 (2024-09-12)**
- Added: Support for 'Classic' and 'Cataclysm Classic' (Note: Not all events have been ported yet)
- Minor code adjustments

**1.0.2 (2024-09-11)**
- Added: New event 'Player death' - An automatic screenshot can now be taken when the player has died

**1.0.1 (2024-09-10)**
- Added: Slash command to open the addon option window
- Minor code adjustments

**1.0.0 (2024-09-10)**
- Initial release
