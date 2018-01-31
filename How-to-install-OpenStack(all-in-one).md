[OS]
> ubuntu 14.04

[Download files]
> devstack.tgz: https://drive.google.com/open?id=1MZZJuhdvUPH7ZN1xvqR9wASKfFSkJ990

> stack.tgz: https://drive.google.com/open?id=1YzkrgkZDQFEo8-1sdwIO9gyFDipc-O5G

[Install git]
> sudo apt-get install git

[Add user: stack]
> unzip devstack.tgz to /home/<br/>
> cd /home/devstack/tools/<br/>
> sudo ./create-stack-user.sh<br/>
> sudo vi /etc/sudoers<br/>
> > \# User privilege specification<br/>
> > root ALL=(ALL:ALL) ALL<br/>
> > stack ALL=(ALL:ALL) ALL<br/>
> sudo su<br/>
> chown –R stack:stack /home/devstack<br/>
> chown –R stack:stack /opt/stack<br/>

[Modify OpenStack config]
> su stack<br/>
> vi /home/devstack/local.conf<br/>
> > HOST_IP=External IP(EX:10.101.136.44)<br/>
> > FLOATING_RANGE=the subnet for VM (EX:"10.101.136.0/24")<br/>
> > Q_FLOATING_ALLOCATION_POOL=the IP range for VM(EX:start=10.101.136.120,end=10.101.136.134)<br/>
> > PUBLIC_NETWORK_GATEWAY=the gateway of the HOST_IP(EX:"10.101.136.254")<br/>
> > PUBLIC_INTERFACE=the interface of the HOST_IP<br/>

[Install OpenStack]
1. su stack<br/>
2. unzip stack.tgz to /opt/<br/>
3. cd /home/devstack<br/>
4. ./stack.sh <br/>
5. get ERROR: openstack.__version__ attribute not found <br/>
6. vim /usr/local/lib/python2.7/dist-packages/openstack/session.py<br/>
7. remove .__version__ from DEFAULT_USER_AGENT = "openstacksdk/%s" % openstack.__version__<br/>
8. ./unstack.sh<br/>
9. ./stack.sh<br/>
10. cd /opt/stack/noVNC<br/>
11. git checkout v0.6.0<br/>

[Delete ipv6 subnet on public network]
> Login Openstack dashboard<br/>
> Go to Network -> Networks<br/>
> delete ipv6-public-subnet<br/>


[Config public network of Openstack]
> Login Openstack dashboard<br/>
> Go to Network -> Networks<br/>
> Click on "public"<br/>
> Click on Edit Subnet of public-subnet<br/>
> Click on Subnet Details<br/>
> Enable DHCP<br/>
> Type 8.8.8.8 on DNS Name Servers<br/>

[Start Openstack]
> su stack<br/>
> ./stack.sh<br/>

[Delete OpenStack]
> cd /home/devstack<br/>
> ./unstack.sh<br/>

[get OpenStack tokens]
~~~
curl -d '{"auth":{"passwordCredentials":{"username": "__YOUR_USER_NAME__", "password": "__YOUR_PASSWORD__"},"tenantName": "__YUOR_TENANT_NAME__"}}' -H "Content-Type: application/json" http://__YOUR_OPENSTACK_IP_ADRESS__:5000/v2.0/tokens
~~~