Quickstart Guide
===


This guide will help you get up and running to use calm. It will get updated
periodically and as of right now we will only set up (Kolla-)Ansible to be
usable.

If you are not part of the calm-team you wont have access to the servers used in
the playbook. You will need at least two servers: One as a control node and one
as a compute/storage node. These may be virtual machines on the same actual
server. You also need root access on these machines. See [setup
nodes](SetupNodes) for instructions on how to set up these nodes.

On to the guide.

## Install dependencies
You will need to install some dependencies on you machine to get up and running.

### System wide dependencies
The system wide dependencies are
```bash
python3-dev libffi-dev gcc libssl-dev
```

#### Ubuntu
Use apt to install the packages.
```bash
sudo apt update
sudo apt install python3-dev libffi-dev gcc libssl-dev
```

### Python dependencies
#### Python virtual environment
We highly recommend using a virtual environment to install python dependencies.
This way you wont accidentally break something in your system or later on in
your Ansible, Kolla-Ansible or OpenStack installation.
If however you don't want to use a virtual environment you should be able to
install the python dependencies by either using `pip --user` or `sudo pip`.

We will assume you will install your virtual environment in the folder you are
in right now with the name `calmenv`. From now on we will use this as the path.
If you want to install your environment somewhere else do so, just be aware that
you might need to change some paths used in the guide.

Create a new virtual environment and activate it.
```bash
python3 -m venv calmenv
source calmenv/bin/activate
```
(As I said `calmenv` is the path to where you want the environment to be.)

**Make sure the environment is activated before continuing!**

Update pip
```bash
pip install -U pip
```

Install Ansible and Kolla-Ansible
```bash
pip install 'ansible<2.10'
pip install kolla-ansible
```


## Clone the repository
```
git clone https://github.com/AurelWeinhold/calm.git
```
Or, if you want to use ssh,
```
git clone git@github.com:AurelWeinhold/calm.git
```

This will clone the repository into the directory `calm` in your current working
directory.
Go into this directory using
```
cd calm
```
as we from now on only need files from within there.  
_From now on I will assume, that you are in the calm directory and all the
paths will reflect that. If you go somewhere else, be reminded that you need to
change the paths._


## Configure Kolla-Ansible
Kolla-Ansible's configuration files are located in `/etc/kolla`. Create the directory
and make your user its owner.
```
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla
```

Copy `globals.yml` into Kolla-Ansible's configuration-directoy.
```
cp -r config/etc/kolla/globals.yml /etc/kolla
```

After cloning the calm repository you should have a multinode inventory file
located at `ansibleinventory/multinode`. In this inventory file you might need
to change IP-Addresses to the actual ones of your servers. Under `[control]` you
will need to replace the IP-Address with the IP-Address to your dedicated
control-node. Under `[compute]` you will need to replace all IP-Addresses with
all your compute nodes.  
*Note that our compute nodes are also our storage nodes. If you want to change
that, you will want to change `[storage:children]` to `[storage]` remove
`compute` underneath the headder and add all your IP-Addresses.*


Check to see if you can reach all your servers by pinging them with Ansible.
Where `$USER` should be replaced by your admin user with which you have exchanged
ssh keys.
```
ansible -i ansibleinventory/multinode all -u $USER -m ping
```
If this task does not fail, congratulations you have finished your very first
steps into calm.

## Openstack Deployment
To deploy you first need to prepare your servers for the bootstrap. We have
created some helper scripts for you to make this easier. Run  
**TODO Which of these need to be called setting the python interpreter and which
of these do not?**
```
ansible-playbook -i ansibleinventory/multinode playbooks/install_apt_dependencies.yml
ansible-playbook -i ansibleinventory/multinode playbooks/create_calmenv.yml
ansible-playbook -i ansibleinventory/multinode playbooks/install_pip_dependencies.yml
```
Then bootstrap your servers using
```
kolla-ansible -i ansibleinventory/multinode -e ansible_python_interpreter=/usr/bin/python3 bootstrap-servers
```
Check if everything went fine by using the following command
```
kolla-ansible -i ansibleinventory/multinode prechecks
```
Now you can deploy:
```
kolla-ansible -i ansibleinventory/multinode deploy
```

## Sources
[OpenStack quick start guide](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
