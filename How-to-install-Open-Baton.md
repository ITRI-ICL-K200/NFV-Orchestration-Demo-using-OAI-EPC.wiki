## OS
* Ubuntu 16.04 (Recommended requirement: 2 CPUs, 2 GB of RAM, 10 GB of disk space).

## Requirements
* `sudo apt-get install curl`

## Install Open Baton
* Install Open Baton:<br/>
 1. `sh <(curl -s http://get.openbaton.org/bootstrap) release`
    * Installation steps:
       1. Choose NFVO version "**5.1.1**" for Ubuntu 16.04. 
       2. Set RabbitMQ broker IP, which can be reached by OpenStack. 
       3. Set RabbitMQ broker PORT: **15672**.
       4. Set password for "admin".
       5. Disable MySQL. (Note: you can enable MySQL in this step if you need to use it.)
       7. Enable HTTPS.
       8. Choose Yes for "Do you want to install also the OpenStack VIM Dirver Plugin" and choose version "**5.1.1**".
       9. Choose Yes for installing VNFM Generic (VNFMG) and choose  version "**5.1.2**".
       10. Disable Fault Management System. (Note: you can enable Fault Management System if you need to use it.)
       11. Disable Auto Scaling Engine. (Note: you can enable Auto Scaling Engine if you need to use it.)
       12. Disable Network Slicing Engine. (Note: you can enable Network Slicing Engine if you need to use it.)
       13. Ignore the following messages:<br/>
This is nc from the netcat-openbsd package. An alternative nc is available in the netcat-traditional package.
 2. `sudo reboot`

## Start/Stop Open Baton
* Start/Stop Open Baton by starting/stopping NFVO and VNFM.
  * NFVO<br/>
start: `sudo openbaton-nfvo start`<br/>
stop: `sudo openbaton-nfvo stop`
  * VNFM<br/>
start: `sudo openbaton-vnfm-generic start`<br/>
stop: `sudo openbaton-vnfm-generic stop`

## Login Open Baton GUI
* Type http://url-to-nfvo:8080 or https://url-to-nfvo:8443 into your browser and login with your account "admin" and its password.

## Others
### Parameters of the configure file
* local of the configure file: /etc/openbaton/openbaton-nfvo.properties
* nfvo.rabbit.brokerIp: RabbitMQ broker IP
* nfvo.rabbit.management.port: RabbitMQ broker PORT
* nfvo.delete.all-status: you can remove vm on any status(True/False)
* nfvo.security.admin.password: password for "admin"
* nfvo.monitoring.ip: the Zabbix server ip
