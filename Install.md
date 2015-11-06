# *<p align="center">Installation of Mupel on your system</p>*
[<img src="https://github.com/EsMaSol/mupel/blob/master/icons/back-button.png" alt="Back" width="100" height="40">](Home) 


-------------
### General

For installation of Mupel and use complete is a Debian or Ubuntu 64 bit x86 system required. This is to have the needed dependencies for
them on known distributions. 64bit is needed to have full functionality there and also for a 32bit build.

Also can it be installed on the 32 bit Version of them, but then it is limited to the OS itself and no cross platform build possible!

Everything except the Linux x86 system becomes installed on user home folder, this does not match the "Filesystem
Hierarchy Standard", but prevent access problems where normally a super user is needed.

Also must be the source of them somewhere on the home folder!

<table>
    <dt><b>Used parts on file system as example of installed Mupel: </b></dt>
    <dd><sub><i>(changes from installed dependencies are not below)</i></sub></dd>
    <thead>
        <tr>
          <th><sub>Own Installed places:</sub></th>
          <th><sub>Description:</sub></th>
        </tr>
    </thead>
    <tr>
        <td>e.g. $HOME/mupel/...</td>
        <td>Mupel itself</td>
    </tr>
    <tr>
        <td>$HOME/.mupel/...</td>
        <td>Settings and emulation sytems</td>
    </tr>
    <tr>
        <td>/var/lib/chroot/vivid64/...</td>
        <td>Ubuntu Linux system accessed by chroot system</td>
    </tr>
    <thead>
        <tr>
          <th><sub>Changed basesystem parts:</sub></th>
          <th></th>
        </tr>
    </thead>
    <tr>
        <td>/etc/schroot/...</td>
        <td>To allow chroot access for the installed build distribution on Linux</td>
    </tr>
    <tr>
        <td>/var/lib/chroot/...</td>
        <td>Where the build systems for Linux becomes installed</td>
    </tr>
    <tr>
        <td>/etc/fstab</td>
        <td>For emulation systems are there bind mount point added</td>
    </tr>
</table>

-------------
### Installation

<b>Step 1:</b>
Download the Mupel on your home folder with:
```bash
git clone http://github.com/EsMaSol/Mupel
```
<b>Step 2:</b>
Change to them and start mupel-install:
```bash
cd Mupel
./mupel-install
```
<b>Step 3:</b>
Select what you want to include:
*<p align="center">![Help Image 4](Mupel-Install-4.png)</p>*
<b>Warning:</b> Mac OS-X and iOS are not included in Mupel itself, related to the rights of them! To use it must guaranteed that Linux is installed on a Apple Mac OS X System!

<b>Step 4:</b>
As next select the Kodi (xbmc) branch where you want to start (default is master):
*<p align="center">![Help Image 5](Mupel-Install-5.png)</p>*

After this step becomes the configuration file stored to ```$HOME/.mupel/mupel.conf```, if you then interrupt the installation and start again becomes this used to prevent set of values again.

<b>Step 5:</b>
Then if you want to include CEF comes this branch where you want to start (default is there currently 2526-kodi):
*<p align="center">![Help Image 6](Mupel-Install-6.png)</p>*

<b>Step 6a (Optional):</b>
If you have selected Mac OS X and needed script for them is not present, can you select a own which maybe handle SSH connection to a external System (Script name is fixed to ```install-systembuild-mac-osx```. 
*<p align="center">![Help Image 7](Mupel-Install-7.png)</p>*
<b>Note:</b> The dialog before becomes ignored if needed script is present on ```./tools/mac-osx/install-systembuild-mac-osx```
(<b>TODO:</b> A helper script must be created for the future which allow access to external normal Mac OS X PC)

<b>Step 6b (Optional):</b>
If you cancel the selection becomes you asked to try again, if you press "No" becomes it cancelled for Mac OS X
*<p align="center">![Help Image 8](Mupel-Install-8.png)</p>*

<b>Step 6c (Optional):</b>
If you canceled to script selection can you continue install without them (Mac OS X disabled) or cancel the complete install:
*<p align="center">![Help Image 9](Mupel-Install-9.png)</p>*

<b>Step 7 (Optional):</b>
The same as before comes if you has selected Apple iOS to install for cross platform build.

<b>Step 8a:</b>
Now becomes <b>Chromium depot tools</b> loaded:
*<p align="center">![Help Image 10](Mupel-Install-10.png)</p>*

<b>Step 8b:</b>
Now comes the original Kodi and the CEF (if enabled) base source code automatic loaded, to allow checks for pull requests:
*<p align="center">![Help Image 11](Mupel-Install-11.png)</p>*
*<p align="center">![Help Image 12](Mupel-Install-12.png)</p>*

<b>Step 9:</b>
Now you go over the steps of enabled systems:
#### Linux x86 system - [Help](Install-Linux)

Linux x86 system with 64 bit is the minimum required system for the use Mupel. It is based upon a [Debian](https://en.wikipedia.org/wiki/Debian) Linux operating system and distribution and can be easily used on [Ubuntu](https://en.wikipedia.org/wiki/Ubuntu_(operating_system)).

If related parts are installed also the use of 32 bit of them is possible, which allow build tests on Kodi and to create binary packages from CEF.

Open [Linux x86 installation guide](Install-Linux) for detailed instructions for installation of them.

#### Windows x86 System - [Help](Windows-Install)

To use Windows inside Mupel is it needed to run related install part. There are several ways inside to add the support of them.

For the use with [Kodi](http://kodi.tv) and [CEF](https://bitbucket.org/chromiumembedded/cef) are only the standard dependencies needed. Only for Mupel is it required to add some further parts (e.g. sshd) which given from [Cygwin](https://www.cygwin.com/).

Open [Windows operation system installation guide](Windows-Install) for detailed instructions for installation of them.

Further are on Windows several parts needed to use with Mupel, which need to become installed manually, see [Installation of needed Windows Applications](Windows-Applications). 

Further are there also other parts which becomes installed automatically on the Cygwin system to reduce the amount of work for the user. The used parts from there described here [Automatic installed Application](https://github.com/EsMaSol/mupel/wiki/Windows-Auto-Applications).

#### Mac OS X x86 System - Help

#### Rasperry PI ARM System - Help

#### Android x86 and ARM System - Help

#### iOS System - Help

-------------

### Table of Contents
 - [General](#general)
 - [Start of installation](#start-of-installation)
  - [Linux x86 system](#linux-x86-system)
  - [Windows](#windows-x86-system)
    - [Installation](#windows-installation)
 - [Remove installed Mupel](#remove-installed-mupel)

-------------
### Remove installed Mupel

-------------
*<p align="center">![Work in progress](http://img.shields.io/badge/work_in-progress-lightgray.svg)</p>*
