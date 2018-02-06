## Download NFV-Orchestration-Demo-using-OAI-EPC
1. `git clone https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC.git`
## Upload OAI image on VIM
1. Download image:<br/>[OAI image](https://drive.google.com/open?id=16GBiVH4Zz1fHhmUCMdXgWkWitc0H4wnx)
2. Upload the image on VIM <br/> 
    >You can use our script [uploadOaiImg.sh](https://raw.githubusercontent.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/master/OpenBaton/uploadOaiImg.sh)
    > > EX: <br>Here we assume that, your OpenStack IP is **10.101.136.30**, the username is **admin**, password is **pass**, and OAI image is oai_compress.img.
<br>`./NFV-Orchestration-Demo-using-OAI-EPC/OpenBaton/uploadOaiImg.sh -u admin -p pass -s 10.101.136.30 -f oai_compress.img`

    > If you want to upload images through dashboard, the following steps will make it.
    > > Type http://url-to-openstack into your browser and login with your account "admin" and its password.
<br/> Go to Compute -> Images
<br/> Click on **Create Image**
<br/> Type **oai_compress** into **Name** field
<br/> Choose **image type** on **Image Source**
<br/> Click on **Choose file**, choose your image
<br/> Choose **QCOW2** on **Format**
<br/> Enable **public** 
<br/> Click on Create Image

## Add Security Group Rules on VID

 > You can use our script [addDefaultSecurityGroupRules.py](https://raw.githubusercontent.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/master/OpenBaton/addDefaultSecurityGroupRules.py)
 > > EX: <br>Here we assume that, your OpenStack IP is **10.101.136.30**, the username is **admin**, password is **pass**.
<br/> `./NFV-Orchestration-Demo-using-OAI-EPC/OpenBaton/addDefaultSecurityGroupRules.py --user admin --pwd pass --openstack 10.101.136.30 `
 
 > If you want to upload images through dashboard, the following steps will make it.
 > > Type http://url-to-openstack into your browser and login with your account "admin" and its password.
 <br/> Go to Compute -> Access & Security
 <br/> Click on Add Rules to add ICMP, SSH, All TCP rules.(Ingress and Engress)

## Start OAI by using Open Baton

1. Register a PoP (on Open Baton ):<br/>
    > Type http://url-to-nfvo:8080 or https://url-to-nfvo:8443 into your browser and login with your account "admin" and its password.
<br/>Go to Manage PoPs -> PoP Instances <br/>
Click on **Register a new PoP** and select the Vim Instance's json file.<br/>
Put above json code on Plain text input (JSON formatted)<br/>
 You can use the following jason code by changing the values to your needs.<br/>
Here we assume that, your OpenStack IP is **10.101.136.30**, the username is **admin**, and password is **pass**.
~~~
 {
  "name":"vim",
  "authUrl":"http://10.101.136.30:5000/v2.0",
  "tenant":"admin",
  "username":"admin",
  "password":"pass",
  "securityGroups": [
    "default"
  ],
  "type":"openstack",
  "location":{
    "name":"k200",
    "latitude":"53.123",
    "longitude":"14.456"
  }
}
~~~
 
2. Create network(on OpenStack ):
    > Using our script files to create Hss and S11:<br/>
[createOaiNetwork.sh](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/createOaiNetwork.sh)<br/>
EX:<br>Here we assume that, your OpenStack IP is **10.101.136.30**, the username is **admin**, and password is **pass**.
<br>`./NFV-Orchestration-Demo-using-OAI-EPC/OpenBaton/createOaiNetwork.sh -u admin -p pass -s 10.101.136.30`
<br/>Or login dashboard, type http://url-to-openstack into your browser and login with your account "admin" and its password.
<br/> Go to network -> networks and click create network to create Hss and S11 networks.<br/>
ref: https://www.youtube.com/watch?v=cIdCjNSZNrg<br/>

3. Configure your ISIM
    > In [Configure Hss](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-configure-and-run-OAI-HSS), it will teach you how to Setup IMSI on Hss.
<br/> When you finish setting ISIM, you have to replace our oai_db.sql with yours.
<br/> Path of oai_db.sql: `./NFV-Orchestration-Demo-using-OAI-EPC/OpenBaton/scripts/oai_db.sql`
 
3. Config your Network Services Descriptor (on Open Baton ): 
     >Type http://url-to-NFVO:8080 or https://url-to-nfvo:8443 into your browser and login with your account "admin" and its password.
<br/> Go to Catalogue -> NS Descriptors and click on On Board NSD -> Upload JSON.
<br/>Put your jason on Insert Your Json field
<br/> You can use the following jason code by changing the values to your needs.<br/> If your OpenStack has S11 and Hss networks, and your ISIM/value k is the same with us, then you don't have to change any values.<br/>
[OpenBaton NSD](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/oai_nsd_sample.txt)<br/>
 
4. Start OAI EPC (on Open Baton ):
    > Login dashboard, type http://url-to-NFVO:8080 or https://url-to-nfvo:8443 into your browser and login with your account "admin" and its password.
<br/>Go to NS Descriptors，then click on Action -> Launch -> Launch

5. check OAI VM status(on Open Baton ):
    >Login dashboard, type http://url-to-NFVO:8080 or https://url-to-nfvo:8443 into your browser and login with your account "admin" and its password.
<br/> Go to Orchestrate NS -> NS Records, then find your NSR.
<br/> If the NFVO finished their work the deployed NSR will change to ACTIVE state.

6. Start your phone:
    > Put a SIM card on your phone, the ISIM and value k of the SIM card must be in the [oai_db.sql](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/oai_db.sql) on your Hss.
<br/>Power on your phone
<br/>Turn on airplane mode on your phone
<br/>Turn off Carrier Aggregation on your phone
7. Configure and start eNB:<br/>[Quick start eNB](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/Quick-start-OAI-eNB)
8. Turn off airplane mode on your phone
9. Now, your phone connect with eNB
