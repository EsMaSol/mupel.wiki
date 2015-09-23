# *<p align="center">Create access over samba from emulation to parent system</p>*
[<img src="https://github.com/EsMaSol/mupel/blob/master/icons/back-button.png" alt="Back" width="100" height="40">](Windows-Applications)

-------------

To have access on Windows to the data present on base system becomes it needed to create a Network file system connection with the use of Samba system.

Available are there as default the $HOME folder from user, the directory which contains the source of Mupel itself, additional are there during install selected other folders present.

To create access, open <b>Windows Explorer</b>, type in on text field the address of them, which is always ```\\10.0.2.4\qemu``` and press enter. Below see you then the available folders.

Then move the icon from text field to your <b>```This PC```</b> icon.

*<p align="center">![Help Image 1](Windows-samba-1.png)</p>*

-------------

Then becomes the <b>```Map Network Drive```</b> Dialog opened, check there that you use Drive <b>```Z:```</b> and press OK.

<b><i>Note:</b></i> Scripts from Mupel used inside Windows are fixed to access on drive <b>```Z:```</b>.

*<p align="center">![Help Image 1](Windows-samba-2.png)</p>*

-------------

Now you have the network drive folders from you parent present there.
*<p align="center">![Help Image 1](Windows-samba-3.png)</p>*

-------------