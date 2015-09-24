# *<p align="center">Create SSH access to Windows</p>*
[<img src="https://github.com/EsMaSol/mupel/blob/master/icons/back-button.png" alt="Back" width="100" height="40">](Windows-Applications)

-------------

### Installing OpenSSH

OpenSSH is what we’ll be using, so if you don’t have it installed, find Cygwin’s setup.exe file and run it.

*<p align="center">![Help Image 0](Windows-cygwin-2.png)</p>*

You can keep all of the same defaults as when you originally set up Cygwin. On the package selection screen, search for <b>“open”</b> and look under the <b>“Net”</b> menu.

*<p align="center">![Help Image 1](Windows-SSH-1.png)</p>*

You’ll see a package called <b>“openssh”</b>. Click under the <b>“New”</b> column, where it says <b>“Skip”</b> until you see an X appear in the </b>“Bin?”</b> column. Look at the previous screenshot for where to click if you’re confused. Hit “Next” and finish up the rest of the setup process, just like you did last time.

-------------

### Configuring OpenSSH in Cygwin

Unlike in most Linux distros, OpenSSH won’t automatically configure itself to run and just work. We need to perform a few easy steps. First, right-click your Cygwin shortcut, and click on <b>```Run as administrator```</b>

*<p align="center">![Help Image 3](Windows-SSH-3.png)</p>*

This will make sure we have the proper privileges for everything. You’ll see an empty Cygwin window come up. If you try now you become the on image below visible error.

*<p align="center">![Help Image 2](Windows-SSH-2.png)</p>*

Enter the following command:
```
ssh-host-config
```

*<p align="center">![Help Image 4a](Windows-SSH-4a.png)</p>*

You becomes asked about Strict Modes should be used? Say yes.

*<p align="center">![Help Image 4](Windows-SSH-4.png)</p>*
You’ll see the script generate some default files, and then you’ll be prompted for whether or not you want to enable “Privilege Separation.” It’s on by default in standard installations of OpenSSH on other systems, so go ahead and say “yes” to the prompt.

*<p align="center">![Help Image 5](Windows-SSH-5.png)</p>*

You’ll be prompted to create a new account with special privileges. Select “yes” and the script will continue.

*<p align="center">![Help Image 6](Windows-SSH-6.png)</p>*

Next, you’ll be asked if you want sshd to run as a service. This will allow you to get SSH access regardless of whether or not Cygwin is currently running, which is what we want. Go ahead and hit “yes” to continue.

*<p align="center">![Help Image 7](Windows-SSH-7.png)</p>*

Next, you’ll be asked to enter a value for the daemon. Enter the following:
```
ntsec
```

*<p align="center">![Help Image 8](Windows-SSH-8.png)</p>*

You’ll see the script give you some information on your system and then it will ask you to create a privileged account with the default username “cyg_server”. The default works well, so type “no” when it asks you if you want to use a different account name, although you can change this if you really like.

*<p align="center">![Help Image 9](Windows-SSH-9.png)</p>*

Of course, you’ll have to enter a password for this account as well.

*<p align="center">![Help Image 10](Windows-SSH-10.png)</p>*

Cygwin will show you your password in plain text for verification, so be sure you’re in a secure place. You’ll see some extra info come up and if all’s well, you’ll get a message that says it successfully completed.

*<p align="center">![Help Image 11](Windows-SSH-11.png)</p>*

You can either restart, or enter the following command to start the sshd service:
```
net start sshd
```
*<p align="center">![Help Image 12](Windows-SSH-12.png)</p>*

Now, you can type “exit” to close this Cygwin instance.

-------------

### User Configuration of SSH

Next, we’ll create the appropriate SSH keys for your user account. Open up Cygwin normally, and enter the following command:
```
ssh-user-config
```

You’ll be asked to create specific keys for your user account, so use what you need. Type “yes”.

*<p align="center">![Help Image 13](Windows-SSH-13.png)</p>*

SSH2 is more secure, so that’s what I recommend to you. After entering a password, you’ll be asked if you want to use that ID to access your machine. Type “yes”.

*<p align="center">![Help Image 14](Windows-SSH-14.png)</p>*

Next, you’ll be asked to create an SSH2 DSA ID file, if you want to use password-less access. I declined at this step.

*<p align="center">![Help Image 15](Windows-SSH-14a.png)</p>*

That’s it! You’re all configured. If you want to test your configuration really quickly, enter the following command in your Cygwin window:
```
ssh –v localhost
```

*<p align="center">![Help Image 16](Windows-SSH-15.png)</p>*

You’ll be asked if you want to continue connecting, so enter “yes” and then enter your password at the prompt. Remember that when you enter your username, it is case-sensitive!

*<p align="center">![Help Image 15](Windows-SSH-15a.png)</p>*

If everything worked out well, you’ll see a normal bash prompt.

-------------

### Allow external access to SSH port 22

*<p align="center">![Help Image 15a](Windows-Java-4.png)</p>*
Click the start button and select <b>```Settings```</b>

*<p align="center">![Help Image 16](Windows-SSH-16.png)</p>*
Go on settings to <b>```About```</b> and select <b>```Additional administrative tools```</b>.

*<p align="center">![Help Image 17](Windows-SSH-17.png)</p>*
Then go there on <b>```Quick access```</b> and select <b>```Windows Firewall with Advanced Security```</b>.

*<p align="center">![Help Image 18](Windows-SSH-18.png)</p>*
On <b>```Inbound Rules```</b> make a right click and select <b>```New Rule...```</b>.

*<p align="center">![Help Image 19](Windows-SSH-19.png)</p>*
Select as rule type <b>Port</b> and click <b>```Next >```</b>.

*<p align="center">![Help Image 20](Windows-SSH-20.png)</p>*
Use field <b>```Specific local ports```</b> and write in <b>22</b> (SSH access port), leave rule on top by <b>```TCP```</b>. Then click <b>```Next >```</b>.

*<p align="center">![Help Image 21](Windows-SSH-21.png)</p>*
In this field leave everything selected. It must be Public to allow SSH access from Parent system.

*<p align="center">![Help Image 22](Windows-SSH-22.png)</p>*
Use <b>```Allow the connection```</b> inside this dialog.

*<p align="center">![Help Image 23](Windows-SSH-23.png)</p>*
Insert the <b>Name</b> and <b>Description</b> you want to have. Click <b>```Finish```</b> and everything is done.

-------------

### Initialize SSH access on global base system

There are two ways possible to add the needed SSH security keys to the global base system. One is the normal by hand how it was done in above description for the emulation system, which is shown on the last two images below.

*<p align="center">![Help Image 26](Windows-SSH-26.png)</p>*

But the manual ways is not needed normally. After press of Start Icon from the emulation, becomes the system checked. If it is not present becomes the Emulation hard disk mounted and the needed keys read from there and added to the base inside the <b>```$HOME/.ssh/config```</b> and <b>```$HOME/.ssh/known_hosts```</b>. 

This is needed to prevent problems if more as one Windows is installed, all of them using IP 127.0.0.1 with from 22 to 2222 translated port on base system, for this becomes it added with identifiers inside the config from SSH. With them is connection not related to IP but only to the emulation name.

After them can be ssh accessed by the use of the system name given during install of the Windows. As example:
```
ssh emu-windows-windows-10-64bit -l Alwin
```
<b><i>Note:</b><i> By the way above is the use of IP not included and if becomes used is the access not certificated. Only with the emulation system name possible.

Here the manual way to add allow access to emulation system.
*<p align="center">![Help Image 24](Windows-SSH-24.png)</p>*
Write:
```
ssh localhost -p 2222 -l Alwin
```
After you press enter is the access by the call of the IP OK

*<p align="center">![Help Image 25](Windows-SSH-25.png)</p>*


-------------

The most of above How to is taken from http://www.howtogeek.com/howto/41560/how-to-get-ssh-command-line-access-to-windows-7-using-cygwin/ and reworked to newest Version.