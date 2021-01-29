<a name="_header"></a> Interface Configuration
===

Before you can deploy Openstack with kolla-ansible you have to make sure that the Interfaces you specified are properly configured.

This guide will assume you use ubuntu 18.04 and we will provide links to external sources for other Linux distributions.

<!---
If you do not want to manually configure you network interfaces you can use the experimental calmnetworkconfig playbook.
-->
## <a name="_sub_network_interfaces"></a> The Network Interface

The First Interface we want to configure is the standard network interface. Openstack will use this Interface for Management traffic and for hosting services like the Horizon Dashboard.

This Interfaces needs a static IP: either through DHCP or through our manual configuration.

If you do not have access to your DHCP Server (most likely your router) or you do not want to change settings there, we have to switch the Interface to a static one. How we do this will be shown [later](#_configuring_a_interface).

## <a name="_sub_neutron_external_interface"></a> The Neutron External Interface

This Interface is used for the virtual networks in your cloud and for internet access from those virtual networks.

It needs to be static. While technically you do not need to set an IP for this interface, we recommend you do and the service we use to make network configuration requires you to set one.

How we configure the Interface will be shown [later](#_configuring_a_interface).

# <a name="_netplan"></a> Netplan and Interfaces

## <a name="_sub_what_is_netplan"></a> What is Netplan?

Netplan is a utility which simplifies network configuration by using easy to write .yaml files to build the actual config.

It also provides tools to safely apply network configuration, even over ssh, to prevent lockout, crashes or the need for physical access to the machines.

## <a name="_sub_install_netplan"></a> Install Netplan

If netplan is not already installed, you may install it with apt on debian/ubuntu systems or with snap:

`sudo apt install netplan.io`

`sudo snap install netplan --edge --classic`

Obviously update your package list for apt or snap to get the latest version of netplan.

# <a name="_configuring_a_interface"></a> Configuring your Interfaces

Netplan has three locations from which it reads config files:

/run/netplan/*.yaml

/etc/netplan/*.yaml

/lib/netplan/*.yaml

Alphabetically later files, no matter what directory in, will amend properties if the property does not already exist and override previous properties if they do.

This means you can keep whatever config files you already have, we just have to add a alphabetically later file to overwrite the things we need.

By naming our config file z_my_config_file_name.yaml we will, in most cases, guarantee that our config overwrites previous keys.

## Matching Interfaces

First of all, how do we match the Interfaces to change their properties.

You can either use the interface name as a key and it will auto match

```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
        eth0:
```

or you can use the match property to match by name, macadress, really any property of the interface and then set a new name.

```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
        mykey:
            match:
                macaddress: "ab:ad:be:ef:ca:fe"
            set-name: my_new_interface_name
```

## Enabling DHCP

To enable DHCP just set dhcp4 or dhcp6 (for ipv4 and ipv6 respectively) to true. You do not need to enable dhcp6 for our cloud.

```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
        dhcpinterface:
            match:
                macaddress: "ab:ad:be:ef:ca:fe"
            set-name: calm0
            dhcp4: true
```

## Making a Interface static

To make a interface static you need a lot more information. 

You need your preferred IP address, the prefix length of your subnet (most likely 24), a Gateway IP address, and one or multiple nameserver IPs or domains.

```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
        eth0:
            addresses:
                - 10.10.10.2/24
            gateway4: 10.10.10.1
            nameservers:
                search: [mydomain]
                addresses: [10.10.10.1, 1.1.1.1]
```

Even if you only have one nameserver address you will need to keep the brackets.

## Applying Configuration

To see errors in your configuration use

`sudo netplan --debug generate`

If your configuration is error free use:

`sudo netplan try` to apply the changes temporarily, if the configuration leads to connection loss, because is was misconfigured netplan will automatically revert after 120 seconds.

If you are renaming your Interfaces, the changes will only show up after a reboot of the machines.

# kolla-ansible setting changes

In the globals.yml you will have to set network_interface and neutron_external_interface. also the internal_vip should be set to the ip of the network interface of the controller_node.

If your machines do not have matching interface names and you did not rename then with netplan, you can overwrite the names in your multinode inventory file.

