#FAQ

* **What is NoDogSplash (NDS)?**  
  NDS shows a special site (called splash page) when a client tries to access the Internet.  
  Usually the client needs to use the splash page to authenticate in some way before being granted access to the Internet.  

* **Why does Nodogsplash not have built in traffic shaping?**  
  It used to, but recent Linux kernels no longer support IMQ (Intermediate queueing device).  
  The original pre version 1 feature has been broken since OpenWrt 12.09 (Attitude Adjustment).  
  **Pull Requests are welcome!**  
  However the OpenWrt package, SQM Scripts (Smart Queue Management), is fully compatible with Nodogsplash and if configured to operate on the Nodogsplash interface (br-lan by default) will provide efficient IP connection based traffic control to ensure fair usage of available bandwidth. A useful link: https://wiki.openwrt.org/doc/howto/sqm

* **Why does NDS not work when there is no Internet? (..and how to fix it)**  
  Your Browser first needs to resolve to some IP address (via DNS) to make the actual HTTP request that can be intercepted by NDS. A solution is to run a DNS server along with NDS that returns a fake IP address when no Internet is present. For dnsmasq (e.g. on OpenWrt), you can use the address=/#/1.2.3.4/ setting in /etc/dnsmasq.conf, or use a [dedicated solution](https://github.com/opentechinstitute/commotion-dnsproxy).

* **Does NDS support IPv6**  
  Not yet. Some basic support has been added but is not yet functional.

* **Why do I get a long delay on some clients before the splash page is served?**  
  Most devices these days are dual stack ipv4/ipv6, and OpenWrt by default has DHCPv6-Service enabled.
Devices will therefore prefer ipv6, getting a dhcp address from the router. However they then get no response from the connection. After some seconds, depending on the device OS version, the device will fall back to ipv4 and retry its captive portal detection and eventually receive the splash page.
Until NodogSplash supports IPv6 the solution is to disable the OpenWrt DHCPv6-Service.
Luci/network/interfaces.
Edit LAN.
Scroll down to DHCP server.
Select IPv6 settings.
Change both Router Advertisement-Service and DHCPv6-Service to disabled.
Click Save and Apply.

* **What is FAS?**  
  FAS is Forward Authentication Service. FAS allows custom dynamic web pages to be served for authentication.  
  FAS configuration consists of "hooks" to these dynamic web pages, somewhere on a separate web server. This server can be on the same device as NDS, on another device on the local network, or on an Internet web hosting service. The custom FAS code is usually written in PHP, but can be any scripting language that the web server supports.   

* **What is PreAuth?**  
  PreAuth is a special implementation of FAS. PreAuth uses Nodogsplash's own Web server to serve custom dynamic web pages.  
  PreAuth code can be written in any scripting language supported on the device, such as BASH, PHP-cli, Python etc. It could also be a compiled application program.  
  In addition, PreAuth also has the advantage of not requiring the resources of a separate Web server, very useful on devices with limited RAM and Flash memory. 

* **What is BinAuth?**  
  BinAuth is a means of executing a script for post Nodogsplash authentication processing. It can be used with all types of FAS configurations or with the basic NDS splash page.  
  It is able to set individual client session timeout intervals and can be passed client credentials for validation.  
  BinAuth code can be written in any scripting language supported on the device, such as BASH, PHP-cli, Python etc. It could also be a compiled application program.

* **What is the difference between Nodogsplash authentication and FAS authentication?**  
  NDS authentication is the process that NDS uses to allow a client device to access the Internet through the Firewall.  
  In contrast, FAS provides a process of "_Credential Verification_", after which FAS, if the verification process is successful, passes the client token to NDS for access to the Internet to be granted.