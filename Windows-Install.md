# *<p align="center">Installation of Windows build Operation System</p>*
[<img src="https://github.com/EsMaSol/mupel/blob/master/icons/back-button.png" alt="Back" width="100" height="40">](install#windows-installation)

-------------

To use Windows as build target, is induced primary with them inside an Emulation system which allow the usage on same Computer system.

The installation from them are available by the global installation <b>./mupel-install</b>, the related script <b>./mupel/tools/windows/install-systembuild-windows</b> can be called also alone, further is on the settings from Mupel a button present to open them.

It allow the installation of different emulation systems to have support for selection of needed independent Windows versions.

<b>For Chromium and CEF, must you have Windows 7 x64 or later. x86 OSs are unsupported.</b>

<b><i>Note:</i></b> The control access from Mupel to them is with port Id 2222 on SSH fixed. It is possible to start several systems together, but the communication with SSH not possible then!
 
Here is the first dialog of the installation system of them, which allow the definition of several options.

The following steps describe the way of installation from a standard DVD-ISO image.

<b><i>Warning:</i></b> Currently must it be minimum Windows 8 to use OpenGL inside for Kodi, due to missing supported drivers about VMWare system graphics (which can also be present from QEmu) for older systems! Build itself is possible with Windows 7.

*<p align="center">![Help Image 1](windows-help-1.png)</p>*

-------------

If there is already a Windows present with given name becomes you asked to delete the old and install from new. If no becomes used stays the old system in and only the own QEmu related parts application parts becomes updated.
*<p align="center">![Help Image 2](windows-help-3.png)</p>*

-------------

If you has selected <b>"Due you want to include virtual additional disk to Windows?"</b> becomes you asked how to add it, you can create a new or select a existing (which can be shared with others).
*<p align="center">![Help Image 13](windows-help-13.png)</p>*

-------------
After press of OK button becomes a dialog opened to select the source Image which can be from normal DVD drive or a ISO image.
*<p align="center">![Help Image 3](windows-help-2.png)</p>*

-------------

After the start it ask you about the <b>sudo</b> password, this is required for installation of them on your system.
*<p align="center">![Help Image 4](linux-help-4.png)</p>*

-------------

The following informs you that now the emulation becomes started to allow installation of Windows with  the normal way. After you has done your work on them shut the Windows down and the installer Mupel is continued then.

<b><i>Note:</i></b> What you are do there inside Windows is what you want. For the installation itself is no special dependency needed on end. Only Mupel itself need several parts to use it for build which are in [Install Mupel dependencies in Windows](install-windows-build-dependencies) described.

*<p align="center">![Help Image 5](windows-help-4.png)</p>*

-------------

Now do your steps on Windows itself and shutdown them on end.
*<p align="center">![Help Image 5](windows-help-5.png)</p>*

-------------

After you have exited QEmu becomes you asked about the folders to share with Windows. The share becomes be done over the samba created from QEmu itself and is available on Windows with ```\\10.0.2.4\qemu```. As default is your <b>$HOME</b> (```\\10.0.2.4\qemu\home```) and the folder where Mupel itself (```\\10.0.2.4\qemu\build```) shared with them. 

You can add also another directory there.

<b><i>Note:</i></b> All defined shares are available to all emulation build systems, see ```~/.mupel/systems/data_share/base``` on your system.
*<p align="center">![Help Image 6](windows-help-6.png)</p>*

First you become asked about the folder do share, after the selection of them can you change the name used for the share in QEmu's smbfs. After them becomes you asked again for another one, this comes so long until you say "No".
*<p align="center">![Help Image 7](windows-help-7.png)</p>*

-------------

Then everything is done and brings you the end dialog and optional a detailed view of them.
*<p align="center">![Help Image 8](windows-help-8.png)</p>*
*<p align="center">![Help Image 9](windows-help-9.png)</p>*

-------------

On end of installation have you this Icon on selected folder for them and inside your main menu. If more as one Windows system is present have you also a selection of system to start.
*<p align="center">![Help Image 11](windows-help-11.png)![Help Image 10](windows-help-10.png)</p>*

-------------

On first start becomes you informed that the ssh access needed keys becomes read from emulation disk.

<b><i>Caution:</i></b> Make sure you have nothing done before by hand with ```qemu-nbd --connect=/dev/nbd0 ...```, this becomes forced to disconnect then!
*<p align="center">![Help Image 12](Windows-SSH-26.png)</p>*
To create SSH access see [SSH access on Windows](SSH-access-on-Windows).