Useful information related to the MSSI-Lab
* [Accounts](https://wiki.isi.jhu.edu/index.php/MSSI_Accounts)
* [VPN client setup](VPN-client-setup)
* [Wifi access](https://wiki.isi.jhu.edu/index.php/WiFi)
* VSphere: `https://shrew.mssi-lab.isi.jhu.edu`
* Shared NTFS folder: `\\sitatunga.mssi-lab.isi.jhu.edu\Shared`
    * To mount above share from Linux
        ```
        $ sudo mkdir /mnt/cifs`
        $ sudo mount -t cifs //sitatunga.mssi-lab.isi.jhu.edu/shared -o username=<MSSI-LAB-USERNAME-HERE> /mnt/cifs
        ```
    * Copy large files using `$ sudo rsync -av --progress <SOURCEFILENAME> <DESTINATIONFILENAME>`