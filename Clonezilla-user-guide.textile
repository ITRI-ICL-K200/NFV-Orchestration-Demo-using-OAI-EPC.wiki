1.	使用Clonezilla USB開機前先到BIOS設定開機順序，因BIOS同時偵測到USB硬碟與source 硬碟，default是source硬碟為第一優先，因此須調整USB硬碟為第一優先，此時USB硬碟才會出現在Boot Device Priority
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/1.png!
此時USB硬碟才會出現在Boot Device Priority如下:
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/2.png!
2.	Clonezilla成功開起的畫面如下:
選 “Clonezilla live(Default settings, VGA 800x600)
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/3.png!
選 “正體中文"
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/4.png!
選 “不要修改鍵盤對應"
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/5.png!
選 “Start Clonezilla"
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/6.png!
選 “device-device”
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/7.png!
選 “Beginner"
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/8.png!
選 “disk_to_local_disk"
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/9.png!
選取source硬碟,在這次的示範中是 “sda”
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/10.png!
選取target硬碟,在這次的示範中是 “sdc”
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/11.png!
選 “-sfsck”
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/12.png!
選 “-pa choose”
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/13.png!
接下來有關詢問 (y/n)都回答 y
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/14.png!
然後開始進行clone硬碟
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/15.png!
!https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/images/16.png!