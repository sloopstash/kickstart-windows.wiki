> [!IMPORTANT]
> To build virtual machines, disable **secure boot** and enable **virtualization** in machine BIOS settings. Entering the machine BIOS settings depends upon your brand and model, so please check the internet to find perfect way to do it. This has to be done in all sort of host machines whether Windows, Mac, or Linux.

Please follow the instructions mentioned below to install and configure the tools required for creating and managing Windows virtual machines.


## Install and configure VirtualBox
- [How to install and configure VirtualBox on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-virtualbox-on-windows-mac-and-linux.html)


## Install and configure Git
- [How to install and configure Git on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-git-on-windows-mac-and-linux.html)


## Install Vagrant
- [How to install Vagrant on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-vagrant-on-windows-mac-and-linux.html)


## Download Windows starter-kit
### Windows
```powershell
# Download Windows starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows
```

### Mac
```bash
# Download Windows starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows

# Change ownership of Windows starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-windows
```

### Linux
```bash
# Download Windows starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-windows.git /opt/kickstart-windows

# Change ownership of Windows starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-windows
```

