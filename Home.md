Welcome to the Skipstone wiki!

https://ineal.me/pebble/skipstone

A fully featured universal media player remote watch app for Pebble that allows you to control several media players such as Plex, VLC, XBMC, and WDTV.

Skipstone is an open-source project by @petehare, @spangborn, and @iNeal.

Available from https://apps.rebble.io/en_US/application/52f1095ba0cb6abe6d002f05?section=watchapps

## PebbleKit JS
Skipstone uses PebbleKit JS, introduced with Pebble SDK 2.0, to make HTTP requests and thus, not require a companion app.

## Universal Remote
Skipstone is a universal remote that supports multiple media players and made with the 8 app limit in mind.

## Multiple Players
Have 3 XBMC players in each room or all your computers have VLC or both of them? With Skipstone, you can control them all.

# FAQs

## Plex

How to add a Plex player to Skipstone?
  * Open Skipstone settings.
  * Add a new Plex player.
  * Enter a friendly name in the Title field.
  * Enter anything else friendly to differentiate from the others in the Subtitle field.
  * Enter the IP address of the machine running Plex Media Server in the Server field. (eg. 10.0.1.8)
  * Tap the Save button when you're done.

## VLC media player

How to set up VLC?
  * Open VLC preferences.
  * Click Show All on the bottom left to switch to advanced settings.
  * Click Main interface under Interface.
  * Select Web checkbox.
  * Click Lua under Main interface.
  * Enter a password in the Lua HTTP password field.
  * Click Save.
  * Restart VLC.

NOTE Under Windows with VLC 3.x I've not had much success with enabling (LUA) http remote support via the GUI. I have had success using the command line parameters specified at https://wiki.videolan.org/documentation:modules/http_intf/, i.e.:

    vlc.exe  --http-host=0.0.0.0 --http-port=8080
    vlc  --http-host 0.0.0.0 --http-port 8080  # Linux

and using password specified in the GUI config. Ensure this is working on vlc machine via; http://localhost:8080 and then specify password (leave username blank).

How to add a VLC player to Skipstone?
  * Open Skipstone settings.
  * Add a new VLC player.
  * Enter a friendly name in the Title field.
  * Enter anything else friendly to differentiate from the others in the Subtitle field.
  * Enter the IP address and port of the computer running VLC in the Server field. (eg. 10.0.1.4:8080)
  * Enter the Lua password we set earlier in the Password field.
  * Tap the Save button when you're done.

## XBMC / Kodi

How to add a XBMC player to Skipstone?
  * Open Skipstone settings.
  * Add a new XBMC player.
  * Enter a friendly name in the Title field.
  * Enter anything else friendly to differentiate from the others in the Subtitle field.
  * Enter the IP address and port of the machine running XBMC in the Server field. (eg. 192.168.1.11:8080)
  * Enter the XBMC Webserver username in the Username field.
  * Enter the XBMC Webserver password in the Username field.
  * Tap the Save button when you're done.

## WD TV

How to add a WDTV player to Skipstone?
  * Open Skipstone settings.
  * Add a new WDTV player.
  * Enter a friendly name in the Title field.
  * Enter anything else friendly to differentiate from the others in the Subtitle field.
  * Enter the IP address of your WDTV in the Server field. (eg. 192.168.1.11)
  * Tap the Save button when you're done.

Also, see https://github.com/clach04/skipstone_server/ for controlling PC/desktop.

---------------

Apple TV (AirControl) support is in branch atv

---------------

## Changelog

#### v1.1.2
Make XBMC and VLC refresh status every 5 seconds.
#### v1.1.1
Add WDTV support.
#### v1.1
Add Plex support.
#### v1.0.1
Fix XBMC authentication issue.
#### v1.0
Initial public release.

## Open Source
Skipstone is open source under the MIT license and its source code is available on https://github.com/Skipstone/Skipstone.