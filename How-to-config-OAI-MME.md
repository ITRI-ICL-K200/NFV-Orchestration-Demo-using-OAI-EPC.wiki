## How to configure mme:
1. Change host name to nano:
~~~
ORGHNAME=`cat /etc/hostname`
sed -i "s/$ORGHNAME/nano/" /etc/hosts
sed -i "s/$ORGHNAME/nano/" /etc/hostname
hostname nano
~~~
2. Configure [mme.conf](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/mme.conf) file
Here we assume that **S1 interface of the mme** is eth0 and ip is 10.101.136.9, **S11 interface of the mme** is eth1 and ip is 10.0.101.10, and **S11 interface of the spgw** is eth1 and ip is 10.0.101.11
~~~
sudo sed -i "s/__MME_S1_C_IP__/10.101.136.9/" /opt/openbaton/scripts/OpenBaton/scripts/mme.conf
sudo sed -i "s/__MME_S1_C_INTERFACE__/eth0/" /opt/openbaton/scripts/OpenBaton/scripts/mme.conf
sudo sed -i "s/__MME_S11_C_IP__/10.0.101.10/" /opt/openbaton/scripts/OpenBaton/scripts/mme.conf
sudo sed -i "s/__MME_S11_C_INTERFACE__/eth1/" /opt/openbaton/scripts/OpenBaton/scripts/mme.conf
sudo sed -i "s/SPGW_PRIVATE_IP/${spgw_S11}/" /opt/openbaton/scripts/OpenBaton/scripts/mme.conf
~~~