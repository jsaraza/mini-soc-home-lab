# Phase 3: <name>

## Boot-start for Splunk (2026-12-16)
**Goal**: Splunk should start by itself after a reboot.  
**Did**: sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk, then sudo reboot    
**Result**: Splunkd.service "enabled" and "active (running)" after the reboot (phase3-boot-start.png)  
**Why it matters**: If Splunk doesnt start after restart the lab logs go nowhere.  
**Problems**: Splunk was not running when I started the session (splunkd 55009 was not running), because nothing started it after the VM was shut down.  


![phase3-boot-start](../screenshots/phase3/phase3-boot-start.png)


## Installing Dev license (2026-12-16)
**Goal:** Install dev license  
**Did:** settings, license, add license  
**Result:** Added trial developer license (<screenshot-name>.png)  
**Why it matters:** The original trial license was 60 days, I applied for the license to extend it to 6 months  
**Problems:** Tried to restart it after installing license but wouldn’t work I just had to exit and go through the steps again  

![phase3-license-applied](../screenshots/phase3/phase3-license-applied.png)  
  
## Reserve stable IP address (2026-12-23)
**Goal:** The goal was to reserve a stable ip address for our homelab  
**Did:** Attempted to access network login to reserve stable IP address  
**Result:** Landlord could not remember login password and I didn't want to ask them to waste time on the phone with Telus to retrieve a password. Tradeoff: Run a small risk of an unstable IP adress   
**Why it matters:** An unstable IP address would halt any machine from connecting to or ssh-ing into the server/homelab  
**Problems:** Password forgotten to access network configurations  


## DC internet access and DNS forwarding (2026-12-23)
**Goal:** Get internet names to work through the DC  
**Did:** 
Checked the DC's gateway, forwarders and connection to 1.1.1.1. Tested
one hop at a time: DC to pfSense, pfSense to router, router to internet. Then ran:  
Set-DnsServerForwarder -IPAddress 1.1.1.1  
**On the DC**:  
Get-NetRoute -DestinationPrefix 0.0.0.0/0  
Get-DnsServerForwarder  
Test-NetConnection 1.1.1.1 -Port 443  
Resolve-DnsName microsoft.com -Server 1.1.1.1  
**On the CL**:  
Resolve-DnsName microsoft.com -Server 192.168.10.10  
**Result:** DC reaches 1.1.1.1 on 443 and resolves microsoft.com directly and
through itself  
![phase1-dc-checks-before](../screenshots/phase1/phase1-dc-checks-before.png)  
![phase1-cl01-dns-after](../screenshots/phase1/phase1-cl01-dns-after.png)
**Why it matters:** We need to resolve how the DC gives domain names to lab machines and client machines so it can have access to the internet  
**Problems:** The DC couldn't reach the internet at first, though its gateway was right. I forgot to turn on the VM for pfsense.   



## Fixed WAN address for pfSense (2026-12-31)
**Goal:** Stop pfSense's WAN address from changing.
**Did:** Changed WAN from DHCP to static: 192.168.1.126/24, gateway
192.168.1.254, IPv6 off. Used console option 2.
**Result:** pfSense pings 1.1.1.1 and the DC reaches 1.1.1.1 on 443
![cr-003-wan-static](../screenshots/phase1/cr-003-wan-static.png)
**Why it matters:** When a lab machine looks up an internet name, the request goes
from the client to the domain controller, then to pfSense, which is the lab's
gateway. pfSense uses NAT to send it out under its own WAN address, so to my home
network, everything from the lab appears to come from 192.168.1.126. Internet access
would still work if that address changed, but anything set to trust it would not. My
desktop's firewall will only accept logs from 192.168.1.126, so a new address would
mean the logs get dropped with no error, and Splunk would go quiet without me knowing.
A static address prevents that.
**Problems:** Forgot the admin password, so I reset it from the console. The web
page refused the gateway because the automatic DHCP one already used that address.
Setting it from the console worked. 
![how-pfsense-reaches-the-internet](../screenshots/phase1/how-pfsense-reaches-the-internet.png)


## Template  
## <Step name> (YYYY-MM-DD)  
**Goal:** <what I was trying to do>  
**Did:** <exact command or clicks>  
**Result:** <what happened> (<screenshot-name>.png)  
**Why it matters:** <one or two sentences, in my own words>  
**Problems:** <what went wrong and what fixed it, or "none">   
