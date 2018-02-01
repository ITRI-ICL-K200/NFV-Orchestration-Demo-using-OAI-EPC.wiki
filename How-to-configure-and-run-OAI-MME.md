## How to configure and run OAI MME:
1. Change host name to nano:
~~~
ORGHNAME=`cat /etc/hostname`
sed -i "s/$ORGHNAME/nano/" /etc/hosts
sed -i "s/$ORGHNAME/nano/" /etc/hostname
hostname nano
~~~
2. Download and configure [mme.conf](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/mme.conf)<br/>
Here we assume that **S1 interface of the mme** is eth0 and ip is 10.101.136.9,<br/>**S11 interface of the mme** is eth1 and ip is 10.0.101.10,<br/> **S11 interface of the spgw** is eth1 and ip is 10.0.101.11
~~~
wget https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/mme.conf
sudo sed -i "s/__MME_S1_C_IP__/10.101.136.9/" mme.conf
sudo sed -i "s/__MME_S1_C_INTERFACE__/eth0/" mme.conf
sudo sed -i "s/__MME_S11_C_IP__/10.0.101.10/" mme.conf
sudo sed -i "s/__MME_S11_C_INTERFACE__/eth1/" mme.conf
sudo sed -i "s/SPGW_PRIVATE_IP/10.0.101.11/" mme.conf
~~~

3. Download and configure [mme_fd.conf](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/mme_fd.conf)<br/>
Here we assume that **s6a interface of the Hss** is eth0 and ip is 10.0.2.2.
~~~
wget https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/mme_fd.conf
sudo sed -i "s/__HSS_PRIVATE_IP__/10.0.2.2/" mme_fd.conf
~~~

4. Copy your mme_fd.conf and mme.conf to **/usr/local/etc/oai/freeDiameter** and **/usr/local/etc/oai**.
~~~
sudo cp mme.conf /usr/local/etc/oai
sudo cp mme_fd.conf /usr/local/etc/oai/freeDiameter
~~~
5. Wait for Hss start up<br/>
Here we assume that **s6a interface of the Hss** is eth0 and ip is 10.0.2.2.<br/>
Below, we provide a bash code to detect status of HSS. 
~~~
while :
do
    ResultForHss3868=`nmap -p 3868 10.0.2.2 | grep open`
    ResultForHss5868=`nmap -p 5868 10.0.2.2 | grep open`
    if [ "X$ResultForHss3868" = "X" ] || [ "X$ResultForHss5868" = "X" ]; then
        echo "wait for HSS"
    else
        echo "HSS is alread up"
        break
    fi
    sleep 1
done
~~~
6. start MME<br/>
`/root/openair-cn/SCRIPTS/run_mme`
