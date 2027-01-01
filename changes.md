# Braille Essentials Changelog

This document lists release changelogs for Braille Essentials add-on.

Note: forked from BrailleExtender in May 2026.

## Version 27.01

* Braille Essentials add-on is incompatible with umanWare BrailleNote Evolve. An error dialog will be shown when attempting to install the add-on on the BrailleNote Evolve.
* Changed input and output braille table switch commands from NVDA+Shift+I and NVDA+Shift+U to Control+Shift+NVDA+I and Control+Shift+NVDA+U, respectively to avoid conflicts with NVDA magnifier commands.

## Version 26.12

* Updated the add-on code to BrailleExtender commit 2feb287d (2026-11-08):
	* NVDA will no longer enter browse mode in Microsoft Word automatically if using braille rotor feature.
* In Microsoft Word, skip rotor focus-context probing when no braille display is connected, avoiding long UI Automation element scans on large documents (contributed by serrebidev).
* NVDA will replace tab characters with appropriate number of space characters (contributed by AdamMagued).

## Version 26.11

* Updated the add-on code to BrailleExtender commit 0434fa63 (2026-10-23):
	* Made the code compatible with reorganized braille support subsystem implemented in NVDA 2026.3.
	* Dropped border color and style settings from document presentation settings.
	* Added a setting to mute NVDA sounds when speech is muted.

## Version 26.10

* Updated the add-on code to BrailleExtender commit abc2ef1d2 (2026-10-01):
	* Fixed an issue with preferred input and output tables setting in Braille Essentials settings interface where unchecking "automatic" value and then closing the dialog is undone the next time the add-on settings dialog opens (BrailleExtender issue 152, contributed by adam magued).

## Version 26.07

* Updated the add-on code to Braille Extender commit 38b6fa35 (2026-07-03), introducing enhanced braille support for Microsoft Excel and localization updates.
* NVDA will honor custom braille routing commands from apps, specifically Punktum (issue 2).
* Changes from BrailleExtender:
	* No statement on add-on store based update process in add-on settings/general category (Braille Essentials does not have a self-updating mechanism).
	* Brailliant B profile: Removed Control+Alt+Tab keystroke emulation (Space with dots 5-6-8/C1+C3+C5) as it conflicts with review copy comand.

## Version 26.05.4

* Updated the add-on code to be based on BrailleExtender commit adc4dca206f (2026-05-16). This resolves bugs including inability to open input braille table overview screen.
* Changes from BrailleExtender:
	* Removed "user guide" menu item (add-on user guide can be opened from add-on store under help menu item).
	* Some document formatting indicators on braille will resemble NVDA's own braille tags, including strikethrough and list items count in browse mode.
	* The add-on's document formatting settings option labels and order will closely resemble NVDA screen reader's own document formatting settings screen.
	* Strong emphasis braille tag is dots 12478/n/dots 14578.
	* In add-on settings, automatic braille input;output braill table selectionbased on current NVDA language will always be visible.

## Version 26.05.2

* NVDA 2025.3.3 or later is required.
* Removed add-on features, commands, and settings included in NVDA screen reader, including speech interrupt when scrolling on same line (2022.3), announce character when routing braille cursor (2024.4), and say current line while scrolling in (2025.1).
* Document formatting tags are now based on NVDA screen reader tags (⣋tag⣙/dots 1-2-4-7-8, tag, dots 1-4-5-7-8).
* Added an installation message informing that BrailleExtender must be disabled when installing Braille Essentials (these add-ons are incompatible).

## Version 26.05.1

* NVDA will no longer fail to report spelling errors and other font attributes in braille when using NVDA 2026.1.

## Version 26.05

* Initial forked add-on release.
* NVDA 2024.1 or later is required.
* Changes from BrailleExtender:
	* User interface and documentation now refers to "Braille Essentials".
	* Removed add-on version from "Braille Essentials" NVDA menu item.
	* Changed add-on homepage and source URL.
	* Removed add-on update check feature and update channel options (add-on updates done through the add-on store).
	* Remove "website" menu item (add-on website can be opened from add-on store).
	* Remove "translation pot file" menu item (no replacement).
