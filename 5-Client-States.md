**A client can have one of 4 states**
* **authenticated**
* **preauthenticated**
* _blocked_
* _trusted_

A client is determed by the MAC address. So every MAC address maps to an client entry.
These states are also used by the firewall to mark all the packets of a client.

## authenticated and preauthenticated
There are two main states in nodogsplash - **authenticated** and **preauthenticated**. Most clients fall into these 2 states.

When the Captive Portal Detection (CPD) of a new client makes a port 80 request, it is **preauthenticated**.

When the client successfully "logs in" its state changes to **authenticated**.

## blocked and trusted
There's also _blocked_ and _trusted_ which are uncommon. An admin must add a client's MAC to the configuration file or assign it on runtime. Neither a _blocked_ client nor a _trusted_ will change their state on it's own. 

_blocked_ means no internet at all for the clients.
_trusted_ means it gets direct internet without any splashpage.

## How can a client get deauthenticated?

* admin used _ndsctl_ utility to manual deauthenticate the user
* client was idle for the  **idle timeout interval**
* client was connected for the **force timeout interval**
* client itself used the deauthenticate url
* NDS was restarted