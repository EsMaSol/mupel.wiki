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

*<p align="center">![Help Image 4](Windows-SSH-4.png)</p>*

You becomes asked about Strict Modes should be used? Say yes.

*<p align="center">![Help Image 5](Windows-SSH-5.png)</p>*
You’ll see the script generate some default files, and then you’ll be prompted for whether or not you want to enable “Privilege Separation.” It’s on by default in standard installations of OpenSSH on other systems, so go ahead and say “yes” to the prompt.

*<p align="center">![Help Image 6](Windows-SSH-6.png)</p>*

You’ll be prompted to create a new account with special privileges. Select “yes” and the script will continue.


-------------

### 