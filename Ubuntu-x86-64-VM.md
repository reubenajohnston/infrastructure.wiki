<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/211886477-5f9ffe1b-3cef-4abf-9e8a-90558e021d40.png" width="50">

# Prerequisites
* Install Vmware Workstation or Fusion (download and licensing details [here](VMWare))
* Download the latest, 64-bit Ubuntu Server **LTS** *.iso [here](https://ubuntu.com/download/server)
# Installation
* Create a new VM guest in Vmware by following the instructions [here](VMWare)
* Boot the new VM
* Go through the steps to install Ubuntu Server in the virtual machine
    * Select "Try or Install Ubuntu Server" and press enter
    * Select your language (use English if you expect me to assist troubleshooting)
    * Continue without updating the installer
    * Configure your keyboard
    * Select Ubuntu Server (default) install
    * Configure your network
    * Configure proxy (likely you don't need one)
    * Configure Ubuntu archive mirror (leave as default as minimal fails to install)
    * Configure your storage
        * Use an entire disk
        * /dev/sda
    * Select continue to confirm destructive action
    * Setup your user profile
    * Select to install OpenSSH server
    * Skip installing featured server snaps
* When installation finishes, detach the *.iso from the virtual DVD drive and shut down the VM
* Snapshot your VM, and name it "Clean install, no setup"
* Boot the Ubuntu Server VM
* Update the VM using `$ sudo apt-get update`
* Install terminator package (so you have a usable terminal after you install the minimal desktop below)
    * `sudo apt-get install terminator`
* Install a minimal desktop (make sure to select lightdm when prompted)
    ```
    $ sudo apt-get install lightdm tasksel net-tools inetutils-traceroute gnome-tweaks -y
    $ sudo tasksel install xubuntu-desktop
    $ sudo service lightdm start
    ```
    * Disable NetworkManager (it is installed by the desktop install above) using: `$ sudo systemctl disable NetworkManager`
* Run gnome-tweaks and enable Maximize/minimize buttons in Window Titlebars section
* Install VMware tools as detailed [here](VMWare)
* Create a shared folder between the host and the VM for file transfers, as detailed [here](VMWare)
* As `su`, safely update /etc/passwd, /etc/shadow and /etc/group (mostly to create all the default groups) `# update-passwd`
* As `su`, run an update
    * `# apt-get update`
* Disable screen locker and power saver settings (it's a VM, let host OS do this)
    * Settings->Privacy->Screen
        * Disable Blank Screen and Lock Screen features
    * Settings->Power Manager
        * Disable Screen Blank
        * Disable Automatic Suspend
* Install gparted packages
    * `sudo apt-get install gparted`
* Set terminator as a Favorite
* Shut the VM down, snapshot your VM, and name it "Clean install"

# Custom VMNet1 network between x2 Ubuntu server VMs
* Ensure that virtual networking for VMNet1 has the VMWare DHCP server disabled
* Setup target and infrastructure Ubuntu server VMs by following the two README.md files referenced [here](https://github.com/jhu-information-security-institute/NwSec/blob/master/config/README.md)



