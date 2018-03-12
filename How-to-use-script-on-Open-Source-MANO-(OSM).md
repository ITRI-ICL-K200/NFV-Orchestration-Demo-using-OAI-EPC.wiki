## Using scripts on OSM:
* Install python 2.7
* Install paramiko
    1. sudo apt-get install python-pip
    2. pip install paramiko
    3. pip install -U Crypto
* Create your scripts
    1. Here we provide a example for you, it will ssh to **140.96.102.29** with using user: **k200** and password: **k200user**, and it will execute the bash code `echo 'test info' > /home/k200/test.txt"`
~~~
import argparse
import logging
import paramiko
import os
import subprocess
import sys
import time
import yaml


def ssh(cmd, host, user, password):
    """ Run an arbitrary command over SSH. """

    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    client.connect(host, port=22, username=user, password=password)

    stdin, stdout, stderr = client.exec_command(cmd, get_pty=True)
    retcode = stdout.channel.recv_exit_status()
    client.close()

    return (
        retcode,
        stdout.read().decode('utf-8').strip(),
        stderr.read().decode('utf-8').strip()
    )

def main():
    try:
        ssh("echo 'test info' > /home/k200/1239.txt","140.96.102.29", "k200", "k200user")
    except Exception as e:
        logger.exception("Exception in {}: {}".format(__file__, e))
        sys.exit(1)

if __name__ == "__main__":
    main()

~~~


* Upload your scripts onto OSM
    1. Login OSM dashboard
<br/>(If you don't know how to login OSM dashboard, you can learn it on [install OSM](https://github.com/ITRI-ICL-K200/NFV-Orchestration-Demo-using-OAI-EPC/wiki/How-to-install-Open-Source-MANO-(OSM)))
    2. Click on your NSD on the left of the dashboard
    3. Click on **ASSETS** on the middle of the dashboard
    4. Click on **BROWSE** on **SCRIPTS**
    5. Choose your scripts
    6. Click on **DESCRIPTOR** on the middle of the dashboard
    7. Click on your NS
    8. Find **INITIAL SERVICE PRIMITIVE** on the left of the dashboard
    9. Click on **ADD** of the **INITIAL SERVICE PRIMITIVE**
    10. Type your script name into the **USER DEFINED SCRIPT** field
    11. Click on **UPDATE** on the middle of the dashboard
* Start your NS
    1. Go to **LAUNCHPAD** -> **DASHBOARD**
    2. Click on **Instantiate Service**
    3. Click on **your NS**
    4. Click on **NEXT**
    5. Type any string on INSTANCE NAME*
    6. Click on **LAUNCH**
    7. Wait for **STATUS** of your **NS** to be **Active**
