The information below explains how a systems administrator should install the state portal software. Some important items to note: deployment uses the Ansible provisioning software, which means you'll be running this deployment using software on your desktop. Also, the remote server to which the portal will be deployed needs resources that include at least 2 processor cores and 8GB of RAM.

## QuickStart walkthrough
Once you do have an instance of the server up and running, you can find a [QuickStart walkthrough here](LINK).

## Pre-Installation Notes:
 * This deployment assumes an Ubuntu 16.04 server
 * For either installation, there are a host of variables that set default values. They are found in the `all.yml` file inside the `group_vars` folder as well as the `.env` file as well. Fill these out before you start your installation.

    ```

## Security
 * This installation process and guide makes no attempt at providing security and/or protection of your server, its configuration, or its associated data. Only you can secure your own server with appropriate credentialing, networking, and application management. Please know that the default credentials are highly insecure and need to be changed; similarly, please ensure you have a locked down access to sensitive web locations such as your Solr server. There are many other steps you can take to secure your server, so consult your own internal policies or the appropriate IT team.

## Installation with Ansible

 * Your server should already be running Ubuntu 16.04. It needs to be remotely accessible through SSH from your client machine and have port 80 accessible. Also, it needs Python 2.7 installed on it. Your server will need at least 8GB of RAM and 2 cores, but more is better.

 * Install [Ansible](http://docs.ansible.com/ansible/latest/intro_installation.html), [Python](https://www.python.org/), and [Passlib](https://pypi.python.org/pypi/passlib) on your client machine. This installation method has not been tested using Windows as client machine, and, therefore, we offer no support for running an installation using Windows as a client. For more information, please refer to these Windows-based instructions: http://docs.ansible.com/ansible/latest/intro_windows.html#using-a-windows-control-machine
   * NB: when installing Passlib, you should be able to simply run `pip install passlib` if you have the pip tool installed. If you're not certain or if that command doesn't successfully run, see the following link for instructions on installing Pip: http://www.pythonforbeginners.com/basics/how-to-use-pip-and-pypi.

 * Exchange ssh keys with your server. 
   * Example command on MacOS

     ```
     ssh-keygen -t rsa
     cat ~/.ssh/id_rsa.pub | ssh USERNAME@IP_ADDRESS_OR_FQDN "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"
     ```

 * Point ansible to remote server. 
   * You do this by creating a file named `hosts` inside the following directory: `/etc/ansible`. If you are using a Linux or MacOS machine, you should have an `etc` directory, but you will probably have to create the `ansible` folder. Place your server's IP address or FQDN in this `hosts` file. If the username you used to exchange keys with the server is anything other than root, you will have to add `ansible_user=YOUR_USERNAME`. Your hosts file could end up looking something like this: `192.168.45.10 ansible_user=USERNAME`. For more information see: http://docs.ansible.com/ansible/latest/intro_getting_started.html#your-first-commands

 * Check your target machine is accessible and ansible is configured by running the following command:
   ```
   ansible all -m ping
   ```
   * A successful response will look something similar to this. Substitute your IP for the one listed below in the example.
     ```
     192.168.45.10 | SUCCESS => {
     "changed": false, 
     "failed": false, 
     "ping": "pong"
     }
     ```

 * Clone this Github repository

 * Until the portal is unhidden, you'll need to login to your server and exchange SSH keys with Github. Generate an SSH key on the server that you'll be running the portal. Login to your Github profile. Go to Settings, SSH and GPG Keys. Add this SSH (public!) key to Github using the New SSH key button. On the server, then follow the instructions to test your SSH connection: https://help.github.com/articles/testing-your-ssh-connection/


 * Create your Mapping
   * Your data needs to go from nested XML into flattened Solr records. This will require you to create a mapping profile. Please refer to the `data-config.xml` file located in the Github repository at `/solr/configsets/um/`. The default build will create a portal that adheres to the Michigan Service Hub's metadata profile, which probably will not match your own. Please see `mapping.md` for the steps in creating this file. After you have written your own `data-config.xml` file, copy the `solrconfig.xml`, `schema.xml`, and `stopwords.txt` sample files from the same `um` directory, and place them all in a folder together. Move them to the server for later.


 * Run ansible playbook
   ```
   ansible-playbook playbook.yml
   ```

 * This installation will take a while. Ansible provisions the server with all of the necessary components and dependencies.

 * After the installation is complete, your server will be ready for configuration. In a web browser, go to your server's IP address. Navigating to `/` will allow you to setup your system defaults (users, appearance, exhibits). Going to `/solr` will take you to the heart of the indexing where you can ingest and search records that will be available on your portal front-end. Login using the following credentials: 
   ```
   username: test@test.com
   password: password
   ```

 * Access via SSH is available through the account below. It has sudo privileges. The password below is correct unless you have changed it inside `group_vars/all.yml`.
   ```
   username: portal
   password: password
   ```

 * Installing your Profile Mapper
   * If you haven't already done so, you will need to create a metadata profile mapper that will 1) allow you to harvest metadata from your ready OAI endpoint and 2) transform those records into the form that the portal expects. You should have already consulted both the Mapping page as well as the earlier instructions that had you save your mapper (and associated files) to the server. Login to your server and run the following commands:
   ```
   cd /opt/state-portal
   docker cp -L LOCATION_TO_YOUR_FOLDER $(docker ps -q -f "name=spotlight_solr"):/opt/solr/server/solr/configsets
   curl http://localhost/solr/admin/cores?action=RENAME&core=portal&other=old
   docker exec -it $(docker ps -q -f "name=spotlight_solr") solr create_core -c portal -d NAME_OF_YOUR_FOLDER
   ```
   Presumably, you will already have a portal Solr core; these commands copy your new Solr configuration to the Solr server, renames the old configuration, then brings up a new Solr index using your configuration files.