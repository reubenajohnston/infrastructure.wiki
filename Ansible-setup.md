Prerequisites:
* SSH access to host
* Install sshpass: `$ sudo apt-get install sshpass`
* Create ssh keys for your user: `$ ssh-keygen -t ed25519 -f id_ed25519 -C <USERNAME>`
* Copy the id_ed25519.pub contents into ~/.ssh
* Copy the key to the container: `$ ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 <USERNAME>@localhost`
* Test the key: `$ ssh -i ~/.ssh/id_ed25519 <USERNAME>@localhost -p 2222`

Setup:
1. Create a venv (note: this command creates the venv files in your current directory): `$ python3 -m venv ansible`
1. Activate your new venv (note: this command assumes you are working in the same directory from where you created the venv): `$ source ansible/bin/activate`
1. Install ansible into the venv: `(ansible)$ pip install ansible`
1. Create your `inventory` and `inventory/group_vars` folders
1. Create your inventory files in the `inventory` folder.  E.g., create `01-attack.yml` with the following contents (assumes the only host to command is localhost)
    ```
    kali2024:
      hosts: localhost
    ```
1. Create your `all.yml` variables file in the `inventory/group_vars` folder.  Example contents are (assumes the localhost to command is running ssh on port 2222):
    ```
    ansible_connection: ssh
    ansible_port: 2222
    ansible_ssh_private_key_file: ~/.ssh/id_ed25519
    ```
1. Verify the inventory: `(ansible)$ ansible-inventory -i inventory --list`
1. Ping the hosts in your inventory (assumes you have setup the <USERNAME> in the hosts being accessed): `(ansible)$ ansible <HOSTNAME> -m ping -i inventory -u <USERNAME>`










