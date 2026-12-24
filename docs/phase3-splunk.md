# Phase 3: <name>

## Boot-start for Splunk (2026-12-16)
Goal: Splunk should start by itself after a reboot.
Did: sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk, then sudo reboot
Result: Splunkd.service "enabled" and "active (running)" after the reboot (phase3-boot-start.png)
Why it matters: If Splunk doesnt start after restart the lab logs go nowhere. 
Problems: Splunk was not running when I started the session (splunkd 55009 was not running), because nothing started it after the VM was shut down.


![phase3-boot-start](../screenshots/phase3/phase3-boot-start.png)


## Installing Dev license (2026-12-16)
**Goal:** Install dev license
**Did:** settings, license, add license
**Result:** Added trial developer license (<screenshot-name>.png)
**Why it matters:** The original trial license was 60 days, I applied for the license to extend it to 6 months
**Problems:** Tried to restart it after installing license but wouldn’t work I just had to exit and go through the steps again

![phase3-license-applied](../screenshots/phase3/phase3-license-applied.png)

## <Reserve stable IP address> (2026-12-23)
**Goal:** The goal was to reserve a stable ip address for our homelab
**Did:** Attempted to access network login to reserve stable IP address
**Result:** Landlord could not remember login password and I didn't want to ask them to waste time on the phone with Telus to retrieve a password. Tradeoff: Run a small risk of an unstable IP adress 
**Why it matters:** An unstable IP address would halt any machine from connecting to or ssh-ing into the server/homelab
**Problems:** Password forgotten to access network configurations


## Template
## <Step name> (2026-12-23)
**Goal:** Get internet names to work through the DC
**Did:** 
On the DC:
Get-NetRoute -DestinationPrefix 0.0.0.0/0
Get-DnsServerForwarder
Test-NetConnection 1.1.1.1 -Port 443
Resolve-DnsName microsoft.com -Server 1.1.1.1
On the CL:
Resolve-DnsName microsoft.com -Server 192.168.10.10
**Result:** <what happened> 
![phase1-dc-checks-before](../screenshots/phase1/phase1-dc-checks-before.png)
**Why it matters:** <one or two sentences, in my own words>
**Problems:** <what went wrong and what fixed it, or "none"> 



## Template
## <Step name> (YYYY-MM-DD)
**Goal:** <what I was trying to do>
**Did:** <exact command or clicks>
**Result:** <what happened> (<screenshot-name>.png)
**Why it matters:** <one or two sentences, in my own words>
**Problems:** <what went wrong and what fixed it, or "none"> 
