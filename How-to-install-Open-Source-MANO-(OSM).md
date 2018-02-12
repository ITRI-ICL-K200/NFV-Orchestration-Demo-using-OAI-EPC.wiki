## OS
* Ubuntu 16.04.1 <br/>(RECOMMENDED: 8 CPUs, 16 GB RAM, 80GB disk and a single interface with Internet access).

## Requirements
* `sudo apt-get install curl git`

## Install Open Source Mano
* Install and start LXD:<br/>
 1. `sudo apt-get update`
    * If you got error: **Problem executing scripts APT::Update::Post-Invoke-Success**.<br/>
You have to remove the libappstream3, type following codes on the command line<br/>
`sudo apt-get remove libappstream3`
 2. `sudo apt-get install -y lxd`
 3. `newgrp lxd`
 4. `sudo lxd init`  
    * Configure LXD with a bridge for networking:
       1. Do you want to configure a new storage pool (yes/no) [default=yes]?**yes**
       2. Name of the storage backend to use (dir or zfs) [default=dir]:**dir**
       3. Would you like LXD to be available over the network (yes/no) [default=no]?**no**
       4. Do you want to configure the LXD bridge (yes/no) [default=yes]?**yes**
       5. Would you like to setup a network bridge for LXD containers now?**yes**
       7. Bridge interface name:**lxdbr0**
       8. Do you want to setup an IPv4 subnet?**yes**
       9. If you later notice network connectivity issues, re-configure lxd and pick a different subnet.**ok**
       10. IPv4 address:**10.186.80.1**
       11. IPv4 CIDR mask:**24**
       12. First DHCP address:**10.186.80.2**
       13. Last DHCP address:**10.186.80.254**
       14. Max number of DHCP clients:**252**
       15. Do you want to NAT the IPv4 traffic?**yes**
       16. Do you want to setup an IPv6 subnet?**no**

* Install and start OSM:<br/>
 1. `wget https://osm-download.etsi.org/ftp/osm-3.0-three/install_osm.sh`
 2. `chmod +x install_osm.sh`
 3. `sudo su`
 4. `./install_osm.sh`
 5. To specify the OSM host, either via an environment variable or via the osm command line<br/>
~~~
export OSM_HOSTNAME=`lxc list | awk '($2=="SO-ub"){print $6}'`
export OSM_RO_HOSTNAME=`lxc list | awk '($2=="RO"){print $6}'`
~~~
 7. Adding VIM (OpenStack) accounts: (e.g. IP address: 10.101.136.41, VIM tenant: "admin", user: "admin", password: "pass")<br/>
`osm vim-create --name openstack-site --user admin --password pass--auth_url http://10.101.136.41:5000/v2.0 --tenant admin --account_type openstack`
8. Login OSM dashboard(e.g. your OSM ip is 10.101.136.22,and your SO-ub ip is 10.186.80.45):<br/> 
    * Out of the OSM PC--> Type **https://10.101.136.22:8443** into your browser.<br/>
In the OSM PC--> Type **https://10.186.80.45:8443** into your browser.<br/>
    * Username is **admin**<br/>
    * Password is **admin**
9. Add vim (OpenStack) account on OSM dashboard:<br/>
(e.g. IP address: 10.101.136.41, VIM tenant: "admin", user: "admin", password: "pass")
    * Go to **ACCOUNTS**
    * Click on **ADD VIM ACCOUNT**
    * Type **VIM_Open_Stack** on NAME *
    * Choose **OpenStack** on SELECT ACCOUNT TYPE
    * Type **admin** on KEY *
    * Type **pass** on SECRET *
    * Type **http://10.101.136.41:5000/v2.0** on AUTHENTICATION URL *
    * Type **admin** on TENANT *
    * Click on **SAVE**
10. Test OSM by using dashboard:
    * Download [cirros_vnf.tar.gz](https://osm-download.etsi.org/ftp/osm-3.0-three/examples/cirros_2vnf_ns/cirros_vnf.tar.gz) 
and [cirros_2vnf_ns.tar.gz](https://osm-download.etsi.org/ftp/osm-3.0-three/examples/cirros_2vnf_ns/cirros_2vnf_ns.tar.gz)
    * Go to **CATALOG**
    * Click on **onBoard**
![789](https://raw.githubusercontent.com/wiki/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/images/osm_onBoard.png)
    * Choose **cirros_vnf.tar.gz** 
    * Click on **onBoard**
    * Choose **cirros_2vnf_ns.tar.gz** 
    * Download the [cirros 0.3.4 image](http://download.cirros-cloud.net/0.3.4/cirros-0.3.4-x86_64-disk.img)
    * Upload the cirros 0.3.4 image on OpenStack, which name is **cirros034**<br/>
You can follow the **Upload OAI image on VIM** steps to upload the cirros 0.3.4 image.<br/>
[Upload OAI image on VIM steps ](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-setup-OAI-by-Open-Baton)
    * Go to **LAUNCHPAD** -> **DASHBOARD**
    * Click on **Instantiate Service**
    * Click on **cirros_2vnf_ns**
    * Click on **NEXT**
    * Type any string on INSTANCE NAME*
    * Click on **LAUNCH**
    * Wait for **STATUS** of your **NS** to be **Active**
## Others
* Check your LXD containers: `lxc list`
    * As a result of the installation, three LXD containers are created in the host: RO, VCA, and SO-ub
* Test cloud-int:
~~~
#cloud-config

# boot commands
# default: none
# this is very similar to runcmd, but commands run very early
# in the boot process, only slightly after a 'boothook' would run.
# bootcmd should really only be used for things that could not be
# done later in the boot process.  bootcmd is very much like
# boothook, but possibly with more friendly.
# - bootcmd will run on every boot
# - the INSTANCE_ID variable will be set to the current instance id.
# - you can use 'cloud-init-per' command to help only run once
bootcmd:
 - echo non-wy yoyoyoyooyoyo >> /etc/hosts
 - [ cloud-init-per, once, mymkfs, mkfs, /dev/vdb ]
~~~
* Add vim with key pair
~~~
osm vim-create --name openstack-site3 --user admin --password pass --auth_url http://10.101.136.41:5000/v2.0 --tenant admin --account_type openstack --config='{sercurity_groups: default, keypair: yolo}'
~~~