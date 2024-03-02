# General steps
1. Create Ubuntu Server, CentOs, and Kali VMs (all with Docker) as detailed on this Wiki
1. Copy the Ubuntu Server VM into a second instance
    1. 1st instance will be the main infrastructure host running Ubuntu Server
    1. 2nd instance will be the target host running Ubuntu Server
1. Follow the [infrastructureVm-README.md](https://github.com/jhu-information-security-institute/infrastructure/blob/main/networking/UbuntuServerX86-64/infrastructureVm-README.md) to setup networking in the main infrastructure host
1. Follow the [targetVm-README.md](https://github.com/jhu-information-security-institute/infrastructure/blob/main/networking/UbuntuServerX86-64/targetVm-README.md) to setup networking in the target host
1. Follow the TODO instructions to setup networking in the CentOS identity management infrastructure host 
1. Follow the [attackVm-README.md](TODO) to setup networking in the attack host



* Open nm-connection-editor and setup eth0 and eth1 adapters
* Install a localhost resolver (see https://github.com/jhu-information-security-institute/infrastructure/wiki/Localhost-resolver)
