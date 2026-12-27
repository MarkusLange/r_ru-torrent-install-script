# rru-torrent-install-script
A menu based [rtorrent](https://github.com/rakshasa/rtorrent) &amp; [ruTorrent](https://github.com/Novik/ruTorrent) installation script

![Logo](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/menu.PNG)

grep the script file:
`wget https://raw.githubusercontent.com/MarkusLange/r_ru-torrent-install-script/main/rrutorrent-install-deamon-script.bash`

make it executable:
`chmod +x rrutorrent-install-deamon-script.bash`

start the GUI with:
`sudo ./rrutorrent-install-deamon-script.bash`

This script is the first of it's kind a GUI based (dialog) installation script for rtorrent and rutorrent, it is loosely based on the work of:
- https://github.com/Kerwood/Rtorrent-Auto-Install
- https://github.com/Bercik1337/rt-auto-install
- https://github.com/arakasi72/rtinst

This script does not work with the scripts above for upgrades or updates!

Now updated since Version 2.2 with a true deamon-mode for rtorrent with a seperate system-user and group for rtorrent, shared with apache2 and the
rtorrent user, now privileged with folder access rights via group access. There is no way to do a feature update (true deamon-mode) from Version 2.1
to Version 2.2, needed reinstallation, but ruTorrent updates with the new script works for installations pre Version 2.2 with the updated Version.

Drop support for Debian 9 (Stretch) and ruTorrent 3.8 with Version 3.6

Drop support for rtorrent 0.9.6 and older with Version 3.8

Use integrated rewritten geoip plugin after ruTorrent 5.3.1 with Version 4.1

Add an option to download the latest rtorrent.rc from rakshasas github so you can update to a newer version when using an more actuall rtorrent and
the possibility to do the env_check.php on your own with Version 4.9

Scripted Installation
![Scriptet](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/I_Scripted%20Installation.PNG)
Configure your Server, select your favorit ruTorrent version and other things

Select our rtorrent user or add a new one
![Select User](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ia_Scripted%20Installation_select_user.PNG)

![Select RTorrent User](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ia_Scripted%20Installation_select_rtorrent_user.PNG)

![rotrrent.rc](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ib_Scripted%20Installation_edit_rtorrent.PNG)

Choose your rtorrent Version from repository or a release Version direcly from git (a seperate script is added to build it direcly from the Master or other Branches, librtorrent-install-from-git.bash, use only if you know what you are doing)
![ruTorrent](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ic_Scripted%20Installation_choose_rTorrent_version.PNG)
(rtorrent can be changed without reinstallation!)

![ruTorrent](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ic_Scripted%20Installation_choose_ruTorrent_version.PNG)
(ruTorrent can be changed without reinstallation!)

Review the Installation Summary, and install everthing if it fits, or arbort it, without making any system changes at all
![Scriptet Summery](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Id_Scripted%20Installation_summary.PNG)

Installation Completed
![Scriptet Complete](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Ie_Scripted%20Installation_complete.PNG)

Secure your communication with a SSL Certificate
![SSL](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/S_Enable%20Renew%20SSL%20for%20VHost.PNG)

Or add WebAuthentification if you want to your VHost
![Webauthentification](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/W_Enable%20Disable%20WebAuth.PNG)

Add a user to the WebAuthentification or remove one 
![Addwebuser](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/A_Add%20User%20to%20WebAuth.PNG)
![Removewebuser](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/U_Remove%20User%20from%20WebAuth.PNG)

Remove unused ruTorrent installations if it is not needed anymore
![RemoveruTorrents](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/Xa_Remove%20unused%20rutorrent%20installations.PNG)

Or remove the installation if it doesn't fit your needs
![Removeall](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/X_Remove%20complete%20rtorrent%20and%20rutorrent%20installation.PNG)

Overview of the installed system
![Installed System Infomation](https://github.com/MarkusLange/r_ru-torrent-install-script/blob/main/screenshots/D_System%20Installed%20Information.PNG)

## Features ##
- GUI
  - full GUI based configuration and installation
  - grep system information by itself
  - works on all Debian based Linux systems (sudo, apt and systemd are needed)
    - Debian (tested 9+)
    - Ubuntu
    - Mint
	- LMDE (Linux Mint Debian Edition)
    - Raspbian
    - Raspberry Pi OS
  - needs only wget, openssh-server and dialog, pre installation
  - choose a present user or add a new one for rtorrent
  - script keeps itself actuall (grep users, rtorrent and ruTorrent Version on startup)
  - Web Authentication can de-/activate on will, users can add or remove via menu
  - SSL support, Self Signed or Let's Encrypt certificate
  - Since max certifcate duration is 398 days added the option to renew the certificate on purpose, for Self Signed and Let's Encrypt (https://www.ssl.com/blogs/398-day-browser-limit-for-ssl-tls-certificates-begins-september-1-2020/)
  - HTTP to HTTPS redirection
  - shows installation log
  - script shows actuall changelog from git
  - will ask by itself for sudo if you start it without
  - script fully silent
  - include option to remove everything installed with this script with the option to keep the downloads
  - include a option to switch from unrar-free to unrar-nonfree (Advanced features of version 3.0 archives are not supported with unrar-free)
  - change rtorrent.rc settings (portrange, random port) or move rtorrent base dir afterwards without reinstallation
  - change rtorrent user retrospektiv
  - add or remove softlink from rtorrent basedir to rtorrent user
  - does env_check.php after the installation added to install.log
- ruTorrent
  - ruTorrent can easily updated/changed
  - add python path to ruTorrent `config.php` to support cloudflare (3.9+)
  - all included plugins supported and loaded (except geoip)
  - deactivate deprecated geoip plugin since php-geoip is last shipped with php7.4
  - integrate geoip2 as replacement for geoip (https://github.com/Micdu70/geoip2-rutorrent) until ruTorrent Version 5.3.1
  - add automatic update for the MaxMind geoip Maps
  - choose to use httprpc in favor of rpc (both works, also simultaneously) for the XMLRPC (https://github.com/Novik/ruTorrent/discussions/2439)
  - did not use deprecated libapache2-mod-scgi (last update 1.13-1.1 02 Jul 2013, https://metadata.ftp-master.debian.org/changelogs//main/s/scgi/scgi_1.13-1.1_changelog)
  - remove Serversignature from Unauthorized HTML redirect from WebAuth (https://www.inmotionhosting.com/support/server/apache/hide-apache-version-and-linux-os/)
  - use localhostmode from ruTorrent (4.0.1+)
  - included support for public_suffix_list.dat (5.3.19) add automatic update for the public_suffix_list.dat
- rtorrent
  - rtorrent can easily updated/changed
  - choose between rtorrent from distro repository and releases from github or afterwards from github master (seperate script: librtorrent-install-from-git.bash)
  - use of secure open_local instead of open_port from rtorrent with rutorrent (https://github.com/rakshasa/rtorrent/wiki/RPC-Setup-XMLRPC)
  - uses latestest rtorrent.rc direct from rtorrent github (https://github.com/rakshasa/rtorrent/wiki/CONFIG-Template)
  - uses deamon.mode for rtorrent (0.9.7+)
  - remove session_lock from rtorrent session so a restart works without complications 
  - move open_local socket to `/run` and rtorrent basedir to `/srv` (https://ubuntu.com/blog/private-home-directories-for-ubuntu-21-04)
  - exclusiv system user and group for rtorrent benefits higher folder permissions (Script V2.2+)
  
## Misc ##
- rtorrent
  - List of rtorrent versions in different linux distributions/releases (https://repology.org/project/rtorrent/versions)
  - List of unrar-nonfree versions in different linux distributions/releases (https://repology.org/project/unrar-nonfree/versions)

## To-Do's ##
- ~~more details~~
- ~~add screenshots to readme~~
- ~~more screenshots~~
- explain the benefits
- ~~add links as knowledgebase for everyone~~
- table of tested Debian based Linux systems
- ~~add window that shows the local installation with all information~~
