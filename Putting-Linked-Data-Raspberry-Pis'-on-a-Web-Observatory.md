This tutorial goes through how one can publish data to a Web Observatory from a Raspberry Pi using a Dynamic DNS service and a home broadband connection.

##Setup a Dynamic DNS Service

Sign up for an account on one of the following free Dynamic DNS providers. This tutorial will go through the process using No-IP.
* [No-IP]
* [Duck DNS]
* [yDNS]
* [Free DNS]
* [DtDNS]

After setting up an account and signing in at No-IP.com:

1. Select Add a Host. 
2. Choose a subdomain name(hostname), which will be the address that your Pi will have on the web.
3. Ensure the option DNS Host(A) is selected.
4. Leave the IP address box as it is.
5. Click Add Host.
6. Download the [No-IP client] for Linux on your Pi.
  * _wget https://www.noip.com/client/linux/noip-duc-linux.tar.gz_ on your Pi
  * OR download it and use SCP to copy it to your pi

[No-IP]:http://www.noip.com/free
[Duck DNS]:http://www.duckdns.org/
[yDNS]:https://ydns.eu/
[Free DNS]:https://freedns.afraid.org/
[DtDNS]:https://www.dtdns.com/
[No-IP client]:https://www.noip.com/download?page=linux
