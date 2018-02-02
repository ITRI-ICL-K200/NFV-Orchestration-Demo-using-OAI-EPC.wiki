## Upload OAI image on VIM
1. Download image:<br/>[OAI image](https://drive.google.com/open?id=16GBiVH4Zz1fHhmUCMdXgWkWitc0H4wnx)
2. Upload the image on VIM <br/> 
    >You can use our script [uploadOaiImg.sh](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/uploadOaiImg.sh)
> > EX: `./uploadOaiImg.sh 'your openstack username' 'your openstack IP' 'your openstack IP'`
Go to Compute -> Images
<br/> Click on **Create Image**
<br/> Type **oai_compress** into **Name** field
<br/> Choose **image type** on **Image Source**
<br/> Click on **Choose file**, choose your image
<br/> Choose **QCOW2** on **Format**
<br/> Enable **public** 
<br/> Click on Create Image
 
## Start OAI by using Open Baton

1. Register a PoP (on Open Baton ):<br/>
    > Login dashboard and go to Manage PoPs -> PoP Instances and click on Register a new PoP and select the Vim Instance's json file.<br/>
put above json code on Plain text input (JSON formatted)<br/>
 You can use the following jason code by changing the values to your needs.
~~~
 {
  "name":"vim",
  "authUrl":"http://your vim ip:5000/v2.0",
  "tenant":"your tenant-name",
  "username":"your username",
  "password":"your password",
  "keyPair":"your keypair",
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
    > Login dashboard and go to network -> networks and click create network to create Hss and S11 networks.<br/>
ref: https://www.youtube.com/watch?v=cIdCjNSZNrg<br/>
Or use our script files to create Hss and S11:<br/>
[createOaiNetwork.sh](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/createOaiNetwork.sh)<br/>
EX:<br/>`./createOaiNetwork.sh 'your openstack username' 'your openstack IP'`

3. Config your Network Services Descriptor (on Open Baton ): <br/> You can use the following jason code by changing the values to your needs.<br/> If your OpenStack has S11 and Hss networks, then you dont have to change any values.<br/>
[OpenBaton NSD](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/oai_nsd_sample.txt)<br/>
     > Login dashboard and go to Catalogue -> NS Descriptors and click on On Board NSD -> Upload JSON.<br/>
 put your jason on Insert Your Json field

4. Start OAI EPC (on Open Baton ):
    >Login dashboard and go to NS Descriptors，then click on Action -> Launch -> Launch

5. check OAI VM status(on Open Baton ):
    >Login dashboard and go to Orchestrate NS -> NS Records, then find your NSR.<br/> If the NFVO finished their work the deployed NSR will change to ACTIVE state.
