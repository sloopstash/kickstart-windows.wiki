> [!IMPORTANT]
> To build VMs, disable **secure boot** and enable **virtualization** in machine BIOS settings. Entering the machine BIOS settings depends upon your brand and model, so please check the internet to find perfect way to do it. This has to be done in all sort of host machines whether Windows, Mac, or Linux.


## Install and configure VirtualBox
- [How to install and configure VirtualBox on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-virtualbox-on-windows-mac-and-linux.html)


## Install and configure Git
- [How to install and configure Git on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-git-on-windows-mac-and-linux.html)


## Install Vagrant
- [How to install Vagrant on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-vagrant-on-windows-mac-and-linux.html)


## Setup Windows starter-kit
### Windows
Below are the steps you can use to setup our Windows starter-kit while using the Windows operating system.

1. Open the **Git Bash** terminal in **administrator** mode.
2. Execute the below commands in the Git Bash terminal to setup our Windows starter-kit.

```powershell
# Download Windows starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows
```

### Mac
Here are the instructions for setting up our Windows starter-kit on a Mac operating system.

1. Open the terminal.
2. Execute the below commands in the terminal to setup our Windows starter-kit.

```bash
# Download Windows starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows

# Change ownership of Windows starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-windows
```

### Linux
You can use the following commands to setup our Windows starter-kit in any Linux-based operating system.

1. Open the terminal.
2. Execute the below commands in the terminal to setup our Windows starter-kit.

```bash
# Download Windows starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows

# Change ownership of Windows starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-windows
```

