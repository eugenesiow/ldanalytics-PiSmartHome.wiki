This tutorial goes through how one can publish data to a Web Observatory from a Raspberry Pi using a Dynamic DNS service and a home broadband connection.

##Setup a Dynamic DNS Service

Sign up for an account on one of the following free Dynamic DNS providers. The recommended one for webobservatory's is webobservatory.me.
* [webobservatory.me]
* [No-IP]
* [Duck DNS]
* [yDNS]
* [Free DNS]
* [DtDNS]

##Webobservatory.me

1. Signup for an account on the [Southampton Web Observatory].
2. Access [webobservatory.me] with you [Southampton Web Observatory] credentials and allow the webobservatory.me application.
3. Click the Add button to add your subdomain and use the ip address 192.168.0.1
4. Setup your DDNS on your Pi according to this [tutorial](https://github.com/eugenesiow/noipy/wiki/Setting-up-DDNS-for-webobservatory.me)

Note that if you are behind a [NAT], your `ifconfig` address will be a local address and you will most likely need to do a port forwarding. This is usually the case if you are using a broadband router.

For this you should follow the manual of your router to configure a port forwarding. You can also find a guide for port forwarding from this [list](http://portforward.com/english/routers/port_forwarding/). You will also want to configure your router to give your Raspberry Pi a fixed (static) IP address instead of assigning one using [DHCP]. This can usually be done in your router settings page and depends on the router you are using. It will require you to provide the mac address of your device which you can find with [this guide] (https://www.dur.ac.uk/cis/lan/mac/linux/) and set a fixed IP address to allocate to your Pi everytime it connects. If you cannot find this setting for your router, you can also try to define it on your Pi with [this guide](http://www.modmypi.com/blog/tutorial-how-to-give-your-raspberry-pi-a-static-ip-address).

You are now all set and have put your Pi on the Web. Now to put your dataset on a Web Observatory.

1. Sign in to your account on a Web Observatory like the [Southampton Web Observatory].
2. Register your dataset and provide the link to it that you have just created following [this guide](https://webobservatory.soton.ac.uk/howto).

##No-IP DDNS Tutorial

This tutorial will go through the process using No-IP.

After setting up an account and signing in at No-IP.com:

1. Select Add a Host. 
2. Choose a subdomain name(hostname), which will be the address that your Pi will have on the web.
3. Ensure the option DNS Host(A) is selected.
4. Leave the IP address box as it is.
5. Click Add Host.
6. Download the [No-IP client] for Linux on your Pi.
  * `wget https://www.noip.com/client/linux/noip-duc-linux.tar.gz` on your Pi
  * OR download it and use SCP to copy it to your Pi
7. Follow the No-IP [dynamic client installation guide](https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client/) to install the dynamic client on your Pi and connect it with your No-IP account. It should automatically be using the host you just added earlier.

You can check your setup with `/usr/local/bin/noip2 -S` and you should be able to see your Pi's IP address that you have now registered with the DDNS provider.
Check the address against the one you see in `ifconfig`. 

Note that if you are behind a [NAT], your `ifconfig` address will be a local address and you will most likely need to do a port forwarding. This is usually the case if you are using a broadband router.

For this you should follow the manual of your router to configure a port forwarding. You can also find a guide for port forwarding from this [list](http://portforward.com/english/routers/port_forwarding/). You will also want to configure your router to give your Raspberry Pi a fixed (static) IP address instead of assigning one using [DHCP]. This can usually be done in your router settings page and depends on the router you are using. It will require you to provide the mac address of your device which you can find with [this guide] (https://www.dur.ac.uk/cis/lan/mac/linux/) and set a fixed IP address to allocate to your Pi everytime it connects. If you cannot find this setting for your router, you can also try to define it on your Pi with [this guide](http://www.modmypi.com/blog/tutorial-how-to-give-your-raspberry-pi-a-static-ip-address).

You are now all set and have put your Pi on the Web. Now to put your dataset on a Web Observatory.

1. Signup for an account on a Web Observatory like the [Southampton Web Observatory].
2. Register your dataset and provide the link to it that you have just created following [this guide](https://webobservatory.soton.ac.uk/howto).

[webobservatory.me]:http://webobservatory.me/
[No-IP]:http://www.noip.com/free
[Duck DNS]:http://www.duckdns.org/
[yDNS]:https://ydns.eu/
[Free DNS]:https://freedns.afraid.org/
[DtDNS]:https://www.dtdns.com/
[No-IP client]:https://www.noip.com/download?page=linux
[NAT]:https://en.wikipedia.org/wiki/Network_address_translation
[DHCP]:https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol
[Southampton Web Observatory]:https://webobservatory.soton.ac.uk/