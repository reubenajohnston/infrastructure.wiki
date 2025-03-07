Prerequisites:
* SSH access to host
* Install sshpass: `$ sudo apt-get install sshpass`
* Create ssh keys for your user: `$ ssh-keygen -t ed25519 -f id_ed25519 -C <USERNAME>`
* Copy the id_ed25519.pub contents into ~/.ssh/authorized_keys
* Copy the key to the container: `$ ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 <USERNAME>@localhost`
* Test the key: `$ ssh -i ~/.ssh/id_ed25519 <USERNAME>@localhost -p 2222`

Setup:
1. Create a venv: `$ python3 -m venv ansible`
1. Activate your new venv: `$ source ansible/bin/activate`
1. Install ansible into the venv: `(ansible)$ pip install ansible`
1. Create your inventory.ini file
    ```
    [<HOSTNAME>]
    localhost:2222 ansible_connection=ssh ansible_ssh_user=<USERNAME> ansible_ssh_private_key_file=~/.ssh/id_ed25519
    ```
1. Verify the inventory: `(ansible)$  ansible-inventory -i inventory.ini --list`
1. Ping the kali2024 group in your inventory: `(ansible)$ ansible ctl -m ping -i inventory.ini`










