# Force shut down a stalled vm
1. go to the shell in proxmox
1. `$ ps aux | grep <VMID>`
1. `$ kill -9 <PID>`

# Spice viewer
1. Ensure the VM hardware's Display and USB are set to SPICE
<img width="1018" height="645" alt="image" src="https://github.com/user-attachments/assets/f6c3afb2-1bdf-44e3-95dd-5742ddae2c35" />
1. Run `remote-viewer` from the remote system that will access the VM via Spice
1. In proxmox web browser, go to the VM and select Console->SPICE.  This will download a file with connection details to your remote system.
<img width="1018" height="655" alt="image" src="https://github.com/user-attachments/assets/9efeb514-8f49-4f35-bfa0-83214291e530" />
1. Connect to the remote-viewer that is running on your remote system by opening the file with connection details on your remote system.
