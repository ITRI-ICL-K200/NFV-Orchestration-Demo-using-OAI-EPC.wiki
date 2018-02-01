## Configure SP-GW
* Change host name
~~~
ORGHNAME=`cat /etc/hostname`
sed -i "s/ubuntu/$ORGHNAME/" /etc/hosts
sed -i "s/$ORGHNAME/spgw/" /etc/hosts
sed -i "s/$ORGHNAME/spgw/" /etc/hostname
hostname spgw
~~~
* Download, copy and configure files<br/>
Here we assume that **the S1U/SGi of the SP-GW** is 10.10.10.2, and interface is eth0.<br/> **The S11 of the SP-GW** is 10.0.101.11, and interface is eth1
~~~
wget https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/spgw.conf
sudo sed -i "s/__SPGW_SGi_INTERFACE__/eth0/" spgw.conf
sudo sed -i "s/__SPGW_S1U_IP__/10.10.10.2/" spgw.conf
sudo sed -i "s/__SPGW_S1U_INTERFACE__/eth0/" spgw.conf
sudo sed -i "s/__SPGW_S11_IP__/10.0.101.11/" spgw.conf
sudo sed -i "s/__SPGW_S11_INTERFACE__/eth1/" spgw.conf
sudo cp spgw.conf /usr/local/etc/oai
~~~
* start spgw<br/>
`/root/openair-cn/SCRIPTS/run_spgw`