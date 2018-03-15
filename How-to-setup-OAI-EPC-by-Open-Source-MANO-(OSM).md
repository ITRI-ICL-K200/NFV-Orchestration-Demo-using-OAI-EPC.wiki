Setup OAI EPC by Open Source MANO (OSM)
1. Create a key pair on the Openstack
2. Put the private key of the key pair on your **SO-ub**<br/>
(If you don't know what is the **SO-ub**, you can learn it from [How to install Open Source MANO (OSM)](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-%28OSM%29))
3. Add vim with key pair on OSM<br/>
(If you don't know how to do it, you can learn it from [How to use CLOUD_INIT on Open Source MANO (OSM)](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-use-CLOUD_INIT-on-Open-Source-MANO-%28OSM%29))
4. Clone OSM files:<br/>`git clone https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC.git`
5. Upload HSS_1.0.tar.gz, MME_1.0.tar.gz, SPGW_1.0.tar.gz and OAI_ENV_2.0.tar.gz on your OSM<br/>
    **File path: NFV-Orchestration-Demo-using-OAI-EPC/OpenSourceMANO/**<br/>
(If you don't know how to do it, you can learn it from [How to install Open Source MANO (OSM)](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-%28OSM%29))
6. Modify **create_oai.py**:
    1. `vim NFV-Orchestration-Demo-using-OAI-EPC/OpenSourceMANO/create_oai.py`
    2. On the line **60**:<br/>Change the `10.101.136.254` of the `add_GW = sudo route add default gw 10.101.136.254` to your gateway ip of the public network on the Openstack
    3. On the line **39**:<br/>Change the `'/root/testInfo/oaikey.pem'` of the `k = paramiko.RSAKey.from_private_key_file('/root/testInfo/oaikey.pem')` to your private key of the key pair on the Openstack
7. Upload the **create_oai.py** onto the **OAI_ENV** on your NSD of the Osm ui<br/>
(If you don't know how to do it, you can learn it form [How to use script on Open Source MANO (OSM)](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-use-script-on-Open-Source-MANO-%28OSM%29))

3. Launch your NSD: **OAI_ENV**
<br/>(If you don't know how to lunch your **NSD**, you can learn it on [install OSM](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-(OSM)))
3. Wait status of NS to be **Active**
4. Enjoy your OAI EPC