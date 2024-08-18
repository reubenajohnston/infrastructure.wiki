# Force shut down a stalled vm
1. go to the shell in proxmox
1. `$ ps aux | grep <VMID>`
1. `$ kill -9 <PID>`