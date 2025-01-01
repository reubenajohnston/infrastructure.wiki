# Notes for running Images in Incus
## Kali image on Ubuntu host
Instructions for starting from a clean Ubuntu server.  Assumes that `/dev/sdb` is an unused disk on your Unbuntu server.
1. Update Ubuntu: 
    ```bash
    sudo apt-get update
    ```
1. Install the display manager and graphical environment:
    ```bash
    sudo apt-get install -y ubuntu-desktop 
    sudo reboot
    ```
1. Install incus (https://linuxcontainers.org/incus/docs/main/installing/):
    ```bash
    sudo apt-get install incus qemu-system incus-tools
    ```
1. Setup incus (https://linuxcontainers.org/incus/docs/main/tutorial/first_steps/):
    ```bash
    sudo adduser <USERNAME> incus-admin
    newgrp incus-admin
    incus admin init
    ```
    You will see something like the following:
        ```
        Would you like to use clustering? (yes/no) [default=no]:
        Do you want to configure a new storage pool? (yes/no) [default=yes]:
        Name of the new storage pool [default=default]:
        Name of the storage backend to use (dir, lvm, lvmcluster, btrfs) [default=btrfs]:
        Create a new BTRFS pool? (yes/no) [default=yes]:
        Would you like to use an existing empty block device (e.g. a disk or partition)? (yes/no) [default=no]: yes
        Path to the existing block device: /dev/sdb
        Would you like to create a new local network bridge? (yes/no) [default=yes]:
        What should the new bridge be called? [default=incusbr0]:
        What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]:
        What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]:
        Would you like the server to be available over the network? (yes/no) [default=no]:
        Would you like stale cached images to be updated automatically? (yes/no) [default=yes]: no
        Would you like a YAML "init" preseed to be printed? (yes/no) [default=no]:
        ```