#FAQ

* **What is NoDogSplash (NDS)?**  
  NDS shows a special site (called splash page) when a client tries to access the Internet. Usually the client needs first to click on some button before being redirected to the actually destination page.
* **Why does traffic shaping does not work?**  
  The recent Linux kernels no longer support imq.
  The original pre version 1 feature has been broken since OpenWrt 12.09 (Attitude Adjustment), because the IMQ (Intermediate queueing device) is no longer supported. **Pull Requests are welcome!** However the OpenWrt package, SQM Scripts (Smart Queue Management), is fully compatible with Nodogsplash and if configured to operate on the Nodogsplash interface (br-lan by default) will provide efficient IP connection based traffic control to ensure fair usage of available bandwidth. A useful link: https://wiki.openwrt.org/doc/howto/sqm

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

* **What is the difference between Nodogsplash authentication and FAS authentication?**  
  NDS authentication is the process that NDS uses to allow a client device to access the Internet through the Firewall.  
  In contrast, FAS provides a process of "_Credential Verification_", after which FAS, if the verification process is successful, passes the client token to NDS for access to the Internet to be granted.