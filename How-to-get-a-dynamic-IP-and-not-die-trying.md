The broadband Internet connection modes with up to 500 Mbps symmetric upload and download speeds are encouraging users to make more creative uses of their Internet connection.

Specifically, these creative uses contemplate, among other things, super-fast access to our home network from anywhere. Or, also, an optimal use of the cloud in some of its meanings, either as a backup for files or to share content.


But these creative modes of use, in some cases, require us to know which public (Internet) IP address our domestic network has. And this is where we will have to work a little to get it without complicating our lives.
[Enterprise router](https://www.fieldengineer.com/blogs/top-seven-enterprise-router-vendors-consider-2018/)is a basic product for any business/enterprise.

WHAT IS A DYNAMIC IP?

The public IP address (Internet) is what defines the identity of our network on the Internet and is visible to the applications and online services that we are using. In addition, it is a unique address, in as much as there can not be more devices connected to the Internet with the same address simultaneously.

We could think that this Internet identifier (the IP address) is assigned, in a unique way, also fixedly to the router that acts as a "bridge" between our connected home computers and the Network. But in most of the connections Internet domestic, this IP address is variable and assigned dynamically, and hence it is called dynamic IP.

The reason for this limitation is the "small" number of IP addresses that had existed until a few years ago, and that forced Internet providers to "look for their lives" to work with changing Internet addresses, dynamically assigned to customers.

To summarize a bit what IP addresses you manage in your home network, you should be clear about these four terms:

-IP Public: It is the IP address of our domestic network "visible" from the Internet "from router to outside". It is assigned to the router. The Internet provider assigns us one as customers.
-IP private: These are the IP addresses of the devices in our local network. They are assigned by the router and have a specific format: 10.xxx.xxx.xxx 0 192.xxx.xxx.xxx. They are not unique, as long as, in the neighbor's house, their connected devices can have the same IPs as ours. They are not visible from the Internet, only "router inside".

- Fixed IP: It is an IP assigned permanently to a network device. Fixed IPs can be public or private.

-IP Dynamic: It is an IP assigned temporarily to a network device. Nothing assures us that a network device will have the same dynamic IP more than a time defined by the router.

The "culprit" of having to handle this mess of addresses is the protocol that was invented in his day to assign IP addresses, called IPv4, with a format XXX.XXX.XXX.XXX. With this format, the maximum number of addresses that can be generated is less than the number of devices that can connect to the network. So the current hierarchy was designed in which the routers connected to the Internet are, at the same time, the gateway for Internet access of the network devices connected to the router.

SOME QUESTIONS

Well, now that you know how to distinguish between public, private, fixed and dynamic IP, you will understand that there may be a fixed or dynamic public IP, as well as a fixed or dynamic private IP. But what is not so easy to understand is how a device with a private IP can access the Internet if its IP address is not unique. Well, the answer is in the router.

And it is the one that manages the network traffic of your "private" devices. Thus, the router "knows" that our mobile has a private IP, say, 192.168.1.23. When from the mobile phone with your private IP access to a web, the router makes the network believe that it is he who wants to go to a given address, and uses the public IP "marked" so that he knows that the request has been made from our mobile and not from the PC.

When the Internet web server returns the content of the page to the public IP of our router, it redirects that traffic to our mobile through its private IP in the local network.

On the other hand, now you can also ask how mobile operators handle the IP addresses of mobiles, wearables, etc. connected through 3G and 4G networks. Well, the answer is, to put it in a way that is understood, that mobile operators use "very large" routers, capable of managing the traffic of all mobile phones that at a given moment connect to the Internet, to which assign private IP addresses.

On the other hand, the IPv4 protocol has already been substituted for a long time: IPv6, with a greater range of assignable IP addresses. But its deployment is done in a progressive way before the impossibility of changing all network devices to be compatible with it. IPv6 is widely used in communications at the infrastructure level, but IPv4 is still used in the domestic environment.
THE DYNAMIC DNS

This is where dynamic DNS services come into play. Services offered by some companies to associate a unique domain name, of the style of "midominio..tal.com", with the home network without worrying about the changes that the IP address may suffer.

The DNS servers are the ones that are responsible for converting the domain names type www.google.com into an IP address. The network connections only know numbers, but imagine that we had to remember the IP address of each web that we visited. For this reason, domain names were born, which allow names to be used instead of numbers to identify web pages. So DNS (Domain Name Server) was invented, which consists "simply" of gigantic conversion tables between names and IP addresses.

These tables are usually fixed, so that each domain corresponds to an IP. Forever. For domestic uses, it was not so important that the IP was fixed. Although to be changing, if we want to give "permanent" uses to our local network for access from outside, we need a domain name that is easy to remember. Those responsible for keeping track of the IP changes of our local network and reflecting it in the Internet DNS conversion tables are the Dynamic DNS.



These Dynamic DNS services are usually configured in the home router itself, in a special section of its configuration menus. Keep in mind that, to know what IP address we have, we need that in some device of our network communicate to the Dynamic DNS service which IP is the good one. And the router, through this configuration section, is responsible for maintaining dynamic DNS services updated with the correct IP.

We can configure more than one, for which we will have to provide the router with our user credentials of the dynamic DNS service that we have chosen so that the router itself can make the IP changes automatically in the dynamic DNS service database.

These services of dynamic DNS what they do, in essence, is to associate with the name "midoninio.tal.com" the IP assigned to us from the Internet provider that we have contracted, keeping track of the changes of address that are produced . In this way, we do not have to manage IP addresses, but domain names much easier to remember.
You only have to register in the corresponding service of each manufacturer, register our connected devices and let the device itself be responsible for letting the servers in the manufacturer's cloud know that the "tal" user has devices connected to the address IP that the Internet provider assigns.

In this way, by entering with a laptop or an app on a mobile phone in the management portal provided by the manufacturer, we can access our remote devices without worrying about their IP address. Either a router, a video surveillance camera or a smart thermostat.

CONFIGURING A DYNAMIC DNS

The configuration of a dynamic DNS begins with the choice of a DDNS (Dynamic DNS) service. In some cases, the router manufacturer itself facilitates this task through agreements with suppliers. This is what happens with D-Link and DynDNS so that we have a domain name such as mydomainname.dlinkddns.com. In this case, the manufacturer (DLink) covers the maintenance costs of the service, which would otherwise be paid.

But there are other DDNS services that have a free basic mode, such as noip in which we can register by providing an email, a password, a username and a domain name that we choose within the possibilities offered by the assistant.

This provider also offers the possibility of using an agent to update the IP address, so that we do not have to configure the router to update it. The agent itself (a program that runs in the background) on our home computer is responsible for monitoring the public IP network and keep the DDNS service up to date. The small print is that we need the computer to be on and permanently connected.

EXAMPLES OF USE

To see a practical example of using these dynamic DNS services, we will use them to remotely access our Orange LiveBox Fiber router.

The first thing is to have configured our account in the DDNS service, which in this case has been noip. 

Then, in the menu of our livebox fiber dedicated to DDNS (DynDNS), we will introduce the data of the DDNS service, both the domain name, as well as the username and password. In this way, the router will update the IP address associated with the domain when it changes.

The next step is to enable the remote configuration of the router in the menu "remote access to the router" in the advanced configuration tab. We will mark the remote access box and enable a username and password. It will also be necessary to configure a "port" to access the router.
