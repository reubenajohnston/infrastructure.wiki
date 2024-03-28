# Install Docker on CENTOS Stream
* See [here](https://docs.docker.com/engine/install/centos) for more information
* Setup the repository
    ```
    $ sudo yum install -y yum-utils
    $ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    ```
* Install Docker Engine using `$ sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
    * If prompted to accept the GPG key, verify that the fingerprint matches `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35`, and if so, accept it.
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker <USERNAME>`
* Create virtual disk for Docker as outlined [here](Docker)
* Customize storage management for Docker as outlined [here](Docker)
* Enable the Docker daemon using `$ sudo systemctl enable docker`
* Start it using `$ sudo systemctl start docker`
* Test Docker was installed correctly: `$ docker run hello-world`
* Shut the VM down, snapshot your VM, and name it "Docker install"
# Docker usage specifics for CentOS Stream
* Create a default CentOS Stream container
    * Pull a default docker container for CentOS Stream using `$ docker pull quay.io/centos/centos:stream9`