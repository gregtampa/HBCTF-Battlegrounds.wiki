## Table of contents
* [What are network modules?](#what-are-network-modules)  
* [How are network modules used in HBCTF-Battlegrounds?](#how-are-network-modules-used-in-HBCTF-Battlegrounds)  
* [Why are network modules useful?](#why-are-network-modules-useful)  
* [Where can I get new network modules from?](#where-can-i-get-new-network-modules-from)  
* [What do network modules actually contain?](#what-do-network-modules-actually-contain)  
* [What does HBCTF-Battlegrounds_metadata.xml actually contain?](#what-does-HBCTF-Battlegrounds_metadataxml-actually-contain)  
* [Where can I get more information on creating network modules](#where-can-i-get-more-information-on-creating-network-modules)

**_TODO re-arrange contents and sections to be similar to services, vulnerabilities and utilities modules_**


## What are network modules?
Network modules are modules that control the interaction between different virtual machines and their network interfaces.

## How are network modules used in HBCTF-Battlegrounds?
Network modules are used to specify thing like network range

## Why are network modules useful?
Network modules control most networking, so if you want to have a dhcp interface, use the network module for it; want to connect two machines together, use the same network range module for it.  
This should show the usefulness and versatility of network modules.

A more complex example where network modules can be used would be where direct attack is not possible so pivoting is needed, the diagram below aims to explain this principle:
```
                           IP addresses
/vpn client desktop        192.168.1.14     <- we have access here

/vpn server                192.168.1.29     <- vpn server needs to be compromised in order to jump
                           192.168.5.12     <- to the internal network the back-end servers are on

/back-end servers          192.168.5.50     <- we want to get here
```

## Where can I get new network modules from?
There currently are not any network module repositories, therefore the only way to get new network modules is by creating them.  
However, there should be a growing number of network modules being developed, these will be added to HBCTF-Battlegrounds's main code base, and can be used in custom scenarios.

## What do network modules actually contain?  
Network modules contain all information necessary to spawn the selected network structure into a virtual machine using vagrant.
A variation on the default module structure is used for base modules.
The module structure for network modules is: 
```
\networks
  \{network_type:#1}
    \{network_name:#1}
      \HBCTF-Battlegrounds_metadata.xml
    \{network_name:#2}
      \HBCTF-Battlegrounds_metadata.xml

  \{network_type:#2}
```

An example using host_only networks is shown below:
```
\networks
  \host_only
    \private_network_1
      \HBCTF-Battlegrounds_metadata.xml
    \private_network_2
      \HBCTF-Battlegrounds_metadata.xml
    \private_network_3
      \HBCTF-Battlegrounds_metadata.xml
```

## What does HBCTF-Battlegrounds_metadata.xml actually contain?
The HBCTF-Battlegrounds_metadata.xml files for the network modules are based on following structure:  
Minimal network HBCTF-Battlegrounds_metadata.xml file
```xml
<?xml version="1.0"?>
<network xmlns="http://www.github/gregtampa/HBCTF-Battlegrounds/network"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.github/gregtampa/HBCTF-Battlegrounds/network">
	
         <name>“”</name>
         <author>“”</author>
         <module_license>MIT // Apache v2 // GPLv3</module_license>
         <description>“”</description>
         <type>public_network // private_network</type>
         <range>***.***.***.*** where * is 0-9</range>
</network>
```

All values network HBCTF-Battlegrounds_metadata.xml file
```xml
<?xml version="1.0"?>
<network xmlns="http://www.github/gregtampa/HBCTF-Battlegrounds/network"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.github/gregtampa/HBCTF-Battlegrounds/network">

	<name>“”</name>
	<author>“”</author>
	<module_license>MIT // Apache v2 // GPLv3</module_license>
	<description>“”</description>
	<type>public_network // private_network</type>
	<range>***.***.***.*** where * is 0-9</range>
	<conflict>
	        <name>“”</name>
	        <author>“”</author>
        	<module_license>“”</module_licence>
        	<description>“”</description>
	        <type>“”</type>
        	<range>“”</range>
        </conflict>
</network>
```

For in depth detail on what HBCTF-Battlegrounds_metadata.xml contains, visit [here](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/HBCTF-Battlegrounds-schemas#networks).

## Where can I get more information on creating network modules?
More detailed information about the general structure of modules can be found in: [Module development overview](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/Module-development-overview#so-what-structure-do-modules-take).  
A detailed analysis of all the different tags and types allowed in the HBCTF-Battlegrounds_metadata.xml and scenario files is in: [HBCTF-Battlegrounds schemas](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/HBCTF-Battlegrounds-schemas#networks).  
A guide to creating your own networks can be found at: [How to create custom networks for HBCTF-Battlegrounds](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/Networks---How-to-create-custom-Networks-for-HBCTF-Battlegrounds)