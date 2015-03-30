## Features
  * Ping
  * Traceroute
  * BGP route
  * quick info (IP routing, BGP status)
  * works over SSH, Linux and Windows supported (Putty Link)

## Users
  * [inAsset Networks](https://inasset.es/lg/)
  * [BigAir Community Broadband](https://lg.bacb.com.au/)
  * [E-Mouse SKY-NET](http://lg.emouse.pl/)
  * [Optronet](http://lg.optronet.pl/)
  * add your own please

## Screenshot
![screenshot](https://github.com/TomHetmer/MikroGlass/wiki/images/mikroglass.png)

## Setup notes
1. API service will not help you, this is done using SSH. API in Mikrotik does not support traceroute, pings, etc. You also need to have the popen() function enabled in PHP.

2. You could start by creating a "secret_user123" on MikroTik, with no password. Restrict him to webserver's IP only. Alternatively restrict the MikroTik's SSHd's IPs if you do not need it for anything else.

3. And give him rights in a new group like this.  
`1 name="secret_group" policy=local,ssh,read,test,!telnet,!ftp,!reboot,!write,!policy,!winbox,!password,!web,!sniff,!sensitive,!api skin=default`

4. The next step is to edit the user field in config  
`user=secret_user123`

5. and change the IP  
`[servers]`  
`fqdn[0]=1.2.3.4`

***

The way it works on Linux is it's not supported to use passwords easily with the OpenSSH client, so you will either have to restrict the user by IP, or use SSH keys. (If the webserver was hacked, nobody will be able to modify anything or read passwords because of the group rights.)

Assuming you have compiled plink exec, then you can also use passwords on Linux. SSH keys are however the standard method of Linux ssh authentication and nothing else should ever be used to log onto a system remotely. (It does not matter much for restricted scripts like this, if you can do the MikroTik group and IP restrictions, so we do not _need_ to use keys. Use them, if you can.).