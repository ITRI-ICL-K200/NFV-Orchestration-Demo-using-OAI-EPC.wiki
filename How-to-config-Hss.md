# Hss
* We setup following IMSI and value k in our [oai_db.sql](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/oai_db.sql)<br/>
If you use then same values, than you don't need to config your Hss.<br/>
　　　IMSI　　　　　　　　　　　　　　　　value k<br/> 	
001010123456701　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456702　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456703　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456704　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456705　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456706　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456707　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456708　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456709　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
001010123456710　　　　0x000102030405060708090a0b0c0d0e0f<br/> 	
* Config your Hss<br/>
On
[oai_db.sql](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/oai_db.sql)
you need to insert your IMSI and value k in the [oai_db.sql](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/blob/master/OpenBaton/scripts/oai_db.sql)<br/>
* EX:<br/>
IMSI: 001010123456701<br/>
value k: 0x000102030405060708090a0b0c0d0e0f<br/>
you need to insert:
~~~ 
('001010123456701', '33638030005', '35609204079305', NULL, 'NOT_PURGED', 120, 50000000, 100000000, 47, 0000000000, 1, 0x000102030405060708090a0b0c0d0e0f, 1, 0, 00000000000000029623, 0x3ac2cc2c8ec64e30aea24e1541174f7e, 0x2117cd3f66beb0811e6c72bc9ba82b3a) 
~~~
　　under the:
~~~
INSERT INTO `users` (`imsi`, `msisdn`, `imei`, `imei_sv`, `ms_ps_status`, `rau_tau_timer`, `ue_ambr_ul`, `ue_ambr_dl`, `access_restriction`, `mme_cap`, `mmeidentity_idmmeidentity`, `key`, `RFSP-Index`, `urrp_mme`, `sqn`, `rand`, `OPc`) VALUES
~~~


