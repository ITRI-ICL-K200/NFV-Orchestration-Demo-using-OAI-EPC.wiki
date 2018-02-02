# Configure and start eNB
1. Start X310 power and connect to PC
> **Start X310 power**
<br/> ![X310 power](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/clonezilla-guide-pics/X310_power.jpg)
<br/> **X310 power on** 
<br/>![X310 power on](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/clonezilla-guide-pics/X310_power_on.jpg)
<br/> **Use PCIe to connect to PC** 
![PCIe](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/clonezilla-guide-pics/PCIe.jpg)
![X310 PCIe](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/clonezilla-guide-pics/X310_PCIe.jpg)
![connect to PC](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/clonezilla-guide-pics/X310_connect_with_pc.jpg)
2. Start up pc 
3. Config eNB (on your pc/X310):
<br/>Config your mcord.4.1.10.25.config:
<br/>`vi mcord.4.1.10.25.config`
~~~
    mme_ip_address      = ( { ipv4       = "mme ipv4";
                              ipv6       = "mme ipv6";
                              active     = "yes";
                              preference = "ipv4";
                            }
                          );
    NETWORK_INTERFACES :
    {
        ENB_INTERFACE_NAME_FOR_S1_MME            = "your interface";
        ENB_IPV4_ADDRESS_FOR_S1_MME              = "your IP/24";

        ENB_INTERFACE_NAME_FOR_S1U               = ""your interface";
        ENB_IPV4_ADDRESS_FOR_S1U                 = "your IP/24";
        ENB_PORT_FOR_S1U                         = 2152; # Spec 2152
    };
~~~
4. Start eNB
~~~
sudo niusrprio_pcie start
./start_enb.sh
~~~