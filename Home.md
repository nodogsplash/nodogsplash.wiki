#FAQ

* **What is NoDogSplash (NDS)?**  
  NDS shows a special site (called splash page) when a client tries to access the Internet. Usually the client needs first to click on some button before being redirected to the actually destination page.
* **Why does NDS not work when there is no Internet?**  
  Your Browser first needs to resolve to some IP address (via DNS) to make the actual HTTP request that can be intercepted by NDS. A solution is to run a DNS server along with NDS that returns a fake IP address when no Internet is present (see [here](https://github.com/opentechinstitute/commotion-dnsproxy)).