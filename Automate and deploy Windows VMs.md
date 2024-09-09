## Configure environment variables
### Supported environment variables
```ini
# Allowed values for $OS_NAME variable.
* windows-10
* windows-11

# Allowed values for $OS_ARCHITECTURE variable.
* amd64
* arm64

# Allowed values for $OS_EDITION variable.
* server
* desktop

# Allowed values for $HYPERVISOR variable.
* virtualbox
* vmware
```

### Set environment variables
```bash
# Store environment variables.
$ export OS_NAME=windows-10
$ export OS_ARCHITECTURE=amd64
$ export OS_EDITION=server
$ export HYPERVISOR=virtualbox
```


## Manage Windows VMs using Vagrant
### Windows
You can use the below commands to create, deploy, and automate Windows VMs on the Windows operating system using Vagrant.

1. Open the **Git Bash** terminal in **administrator** mode.
2. Execute the below commands in the Git Bash terminal to build, deploy, and automate Windows VMs.

```powershell
# Switch to Windows starter-kit directory.
$ cd /opt/kickstart-windows

# Boot Windows VM using Vagrant.
$ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant up

# SSH to Windows VM using Vagrant.
$ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant ssh

# Exit from Windows VM.
$ exit

# Halt Windows VM using Vagrant.
$ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant halt

# Provision Windows VM using Vagrant.
$ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant provision

# Destroy Windows VM using Vagrant.
$ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant destroy
```

### Mac and Linux
You can use the following commands to build, deploy, and automate Windows VMs on a Mac or Linux operating system using Vagrant.

1. Open the terminal.
2. Execute the below commands in the terminal to build, deploy, and automate Windows VMs.

```bash
# Switch to Windows starter-kit directory.
$ cd /opt/kickstart-windows

# Boot Windows VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant up

# SSH to Windows VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant ssh

# Exit from Windows VM.
$ exit

# Halt Windows VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant halt

# Provision Windows VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant provision

# Destroy Windows VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$OS_ARCHITECTURE/$OS_EDITION vagrant destroy
```

