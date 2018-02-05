## OS
* Ubuntu 14.04 (Recommended requirement: 8 CPUs, 32 GB of RAM, 512 GB of disk space).

##  Download files
* [devstack.tgz](https://drive.google.com/open?id=1MZZJuhdvUPH7ZN1xvqR9wASKfFSkJ990)
* [stack.tgz](https://drive.google.com/open?id=1YzkrgkZDQFEo8-1sdwIO9gyFDipc-O5G)

## Install git
* `sudo apt-get install git`

## Add user: stack
* Unzip devstack.tgz to /home/ (Assume you are in the directory which contains devstack.tgz).<br/>
`sudo tar zxvf devstack.tgz -C /home/`<br/>
* `cd /home/devstack/tools/`<br/>
* `sudo ./create-stack-user.sh`<br/>
* Add **stack ALL=(ALL:ALL) ALL** into /etc/sudoers:<br/>
`sudo vi /etc/sudoers`<br/> 
  > \# User privilege specification<br/>
  > root ALL=(ALL:ALL) ALL<br/>
  > **stack ALL=(ALL:ALL) ALL**<br/>
* `sudo su`<br/>
* `chown –R stack:stack /home/devstack`<br/>
* `chown –R stack:stack /opt/stack`<br/>

## Modify OpenStack config
* `sudo su`<br/>
* `su stack`<br/>
* We assume the HOST_IP is **10.101.136.44** which is on eth0. The floating range (subnet) for eth0 is **10.101.136.0/24**. The IP range for VMs is from **10.101.136.120** to **10.101.136.134**. The gateway of eth0 is **10.101.136.254**. (Change any value according to your network setting.)<br/>
`vi /home/devstack/local.conf`
  > HOST_IP=10.101.136.44<br/>
  > FLOATING_RANGE=10.101.136.0/24<br/>
  > Q_FLOATING_ALLOCATION_POOL=start=10.101.136.120,end=10.101.136.134 <br/>
  > PUBLIC_NETWORK_GATEWAY=10.101.136.254<br/>
  > PUBLIC_INTERFACE=eth0<br/>

## Install OpenStack
1. `sudo su`<br/>
2. `su stack`<br/>
3. Unzip stack.tgz to /opt/ (Where stack.tgz was download to <Download-Path>).<br/>
`cd /opt` <br/>
`tar zxvf <Download-Path>/stack.tgz`<br/>
4. `cd /home/devstack`<br/>
4. `./stack.sh` <br/>
5. Get ERROR: **openstack.\_\_version\_\_ attribute not found**.<br/>
6. `sudo vi /usr/local/lib/python2.7/dist-packages/openstack/session.py`<br/>
7. Remove **.\_\_version\_\_** from **DEFAULT_USER_AGENT = "openstacksdk/%s" % openstack.\_\_version\_\_**.<br/>
    > DEFAULT_USER_AGENT = "openstacksdk/%s" % openstack
8. `./unstack.sh`<br/>
9. `./stack.sh`<br/>

## Delete ipv6 subnet on public network
* Type http://url-to-openstack into your browser and login with your account "admin" and its password.<br/>
* Login Openstack dashboard.<br/>
* Go to Network -> Networks.<br/>
* delete ipv6-public-subnet.<br/>

## Manage Security Group Rules: default
* Type http://url-to-openstack into your browser and login with your account "admin" and its password.<br/>
* Login Openstack dashboard.<br/>
* Go to Compute -> Access & Security
* Click on Add Rules to add ICMP, SSH, All TCP rules.(Ingress and Engress)

## Configure public network of Openstack
* Type http://url-to-openstack into your browser and login with your account "admin" and its password.<br/>
* Login Openstack dashboard.<br/>
* Go to Network -> Networks.<br/>
* Click on "public".<br/>
* Click on Edit Subnet of public-subnet.<br/>
* Click on Subnet Details.<br/>
* Enable DHCP.<br/>
* Type 8.8.8.8 on DNS Name Servers.<br/>
## Others
### Start Openstack
* `sudo su`<br/>
* `su stack`<br/>
* `cd /home/devstack`<br/>
* `./stack.sh`<br/>

### Delete OpenStack
* `sudo su`<br/>
* `su stack`<br/>
* `cd /home/devstack`<br/>
* `./unstack.sh`<br/>

### Get OpenStack tokens
~~~
curl -d '{"auth":{"passwordCredentials":{"username": "__YOUR_USER_NAME__", "password": "__YOUR_PASSWORD__"},"tenantName": "__YUOR_TENANT_NAME__"}}' -H "Content-Type: application/json" http://__YOUR_OPENSTACK_IP_ADRESS__:5000/v2.0/tokens
~~~