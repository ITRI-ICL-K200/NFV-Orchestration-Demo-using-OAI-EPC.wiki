# How to install OpenBaton

## OS
* ubuntu 16.04

## pre install 
* sudo apt-get install curl

## install OpenBatonb
* install Open Baton:<br/> sh <(curl -s http://get.openbaton.org/bootstrap) release
* install step:
 * 1. Choose NFVO version 5.1.1 for ubuntu 16.04
 * 2. Set RabbitMQ broker IP, which should be connected to VIM
 * 3. Set RabbitMQ broker PORT: 15672
 * 4. Set password for "admin"
 * 5. According to your needs, enable/unable MySQL
 * 7. Enable HTTPS
 * 8. Choose OpenStack VIM Driver Plugin version 5.1.1
 * 9. Choose VNFM Generic version 5.1.1
 * 10. According to your needs, enable/unable Fault Management System
 * 11. According to your needs, enable/unable Auto Scaling Engine
 * 12. According to your needs, enable/unable Network Slicing Engine
 * 13. sudo init 6 #reboot
 * ignore following message:<br/> This is nc from the netcat-openbsd package. An alternative nc is available in the netcat-traditional package.
 * local of the configure file: /etc/openbaton/openbaton-nfvo.properties

## parameter of the configure file
* nfvo.rabbit.brokerIp: RabbitMQ broker IP
* nfvo.rabbit.management.port: RabbitMQ broker PORT
* nfvo.delete.all-status: you can remove vm on any status(True/False)
* nfvo.security.admin.password: password for "admin"
* nfvo.monitoring.ip: the Zabbix server ip

## start/stop Open Baton
* to start/stop nfvo and vnfm to start/stop OpenBaton 
 * nfvo

 ~~~
start: sudo openbaton-nfvo start
stop : sudo openbaton-nfvo stop
 ~~~
 * vnfm

 ~~~
start: sudo openbaton-vnfm-generic start
stop : sudo openbaton-vnfm-generic stop
 ~~~

## Login OpenBaton GUI
* Typing http://url-to-nfvo:8080 or https://url-to-nfvo:8443 into your browser is the following login form


