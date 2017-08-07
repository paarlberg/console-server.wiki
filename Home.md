Welcome to the console-server wiki!

# console-server
Building a multi-purpose Raspberry Pi console server with strict mapping of USB ports and network troubleshooting tools.

Requirements:
* Raspberry Pi with Jessie
* USB cables

1. Update the Raspberry Pi to the latest packages

    `sudo apt-get update && apt-get upgrade
     sudo rpi-update`

    Reboot the system

2. Install nice-to-have tools

    `sudo apt-get install tshark tcpdump wireshark nmap minicom ser2net`

3. Configure remote-access services
    `sudo raspi-config`
    *  1 Change User Password
    *  2 Hostname   
    *  3 Boot Options > B1 Desktop / CLI > B1 Console
    *  5 Interfacing Options > P3 VNC
    *  7 Advanced Options > A1 Expand Filesystem 

    Reboot the system

4. Map physical USB ports to strict logical devices
   `Copy 88-oobm.rules file to /etc/udev/rules.d/`
5. Install ser2net package
    `wget https://sourceforge.net/projects/ser2net/files/ser2net/ser2net-3.4.tar.gz/download
     mv download ser2net-3.4.tar.gz
     tar xzf ser2net-3.4.tar.gz
     cd ser2net-3.4
     ./configure
     make
     sudo make install`
6. Configure ser2net
    copy ser2net.conf to /etc/ser2net/ser2net.conf
7. Making ser2net start on boot