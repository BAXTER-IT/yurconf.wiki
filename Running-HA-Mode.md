**Requirements**

* 2 servers with yurconf software installed
* 3 Free IPs - 1 per server and 1 more free ( will be shared ) 

**How-to**

   Manual describe general procedure to prepare HA system on CentOS 6 servers.

**Install software:**

1. Add epel repo into system 
`rpm -Uvh http://fedora.ip-connect.vn.ua/fedora-epel/6/i386/epel-release-6-8.noarch.rpm`

2. Install required software
`yum -y install haproxy keepalived`

3. 


