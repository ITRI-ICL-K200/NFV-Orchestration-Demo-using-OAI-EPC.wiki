## Using cloud-int on OSM:
* [install OSM](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-(OSM))
* Create your key pair and put it on your OSM or OpenStack to login your VMs.
  1. Login OSM dashboard.
<br/>(If you don't know how to login OSM dashboard, you can learn it on [install OSM](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-(OSM)))
  2. Go to **CATALOG** and click on **NSD**
  3. Click on **your NSD** 
  4. Add your **KEY PAIR** on OSM by using right side's toolbar  
* Create your cloud-int file:
<br/>We provide a example for you, it will add **test cloud** into **/etc/hosts** on your VMs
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
 - echo "test cloud" >> /etc/hosts
 - [ cloud-init-per, once, mymkfs, mkfs, /dev/vdb ]
~~~
* Upload your cloud-int file
  1. Click on **VNFD**
  2. Click on **your VNFD** 
  3. Click on **ASSETS** 
  4. Find the **CLOUD_INIT** and click on **BROWSE**
  5. Choose your cloud-int file(Here we assume that the name of cloud-int file is **test.sh**)
* On board your cloud-int file
  1. Click on **DESCRIPTOR** 
  2. Click on **your VNFD** 
  3. Click on **your VDU** 
  4. Find out **CLOUD INIT INPUT** on right toolbar
  5. Choose **filename**
  6. Type the name of your cloud-int file into **CLOUD INIT FILE**(Here we type **test.sh** into the filed)
* Launch your **NSD**
<br/>(If you don't know how to lunch your **NSD**, you can learn it on [install OSM](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-(OSM)))
* Check your CLOUD_INIT is working or not
  1. Login your VMs with your keypair
<br/>Here we assume that, the keypair is **test.pem**, the default user is **ubuntu** and the ip of the VM is **10.101.136.129**
<br/>`ssh -i test.pem ubuntu@10.101.136.129`
  2. Check your **/etc/hosts** on your VM
<br/>`vi /etc/hosts`
  3. If **/etc/hosts** contain the string(**test cloud**), then the CLOUD_INIT is working
* Others
    * Add vim with key pair:<br/>
Here we assume that, the vim is **OpenStack**, the user is **admin**, the password is **pass**, the ip of OpenStack is **10.101.136.41**, the tenant is **admin**, and the keypair is **testkey** (the keypair must be own by OpenStack).
~~~
osm vim-create --name openstack-site3 --user admin --password pass --auth_url http://10.101.136.41:5000/v2.0 --tenant admin --account_type openstack --config='{sercurity_groups: default, keypair: testkey}'
~~~