# Kali
* Download [meerkat-UDP4-1194-config.zip](https://gemsbok.isi.jhu.edu/vpn/meerkat-UDP4-1194-config.zip) and unzip it
* Copy the files into /etc/openvpn/client
* Settings->Advanced Network Configuration
* Select + (Add a new connection)
* Under VPN, select Import a saved VPN configuration
* Select /etc/openvpn/client/meerkat-UDP4-1194.ovpn
* Type your mssi-lab username and password into the Authentication section's fields and click Save
* To connect the tunnel, left click on the network icon on the right side of the task bar and select `VPN Connections->meerkat-UDP4-1194`
* To validate connectivity, try pinging `shrew.mssi-lab.isi.jhu.edu`
# Other instructions
* See [VPN access](https://wiki.isi.jhu.edu/index.php/VPN)