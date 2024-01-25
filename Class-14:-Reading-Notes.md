# Intrusion Detection and Prevention Systems (IDS/IPS) [The Pros and Cons of Network Intrusion Detection Systems] (https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)
- IDS and IPS tools are very useful tools that provide great benefits to organizational network security.  

## List 2 differences between firewalls and an IDS?
- IDS systems are used to monitor network traffic for suspected malicious activity, but a firewall is used to block malicious traffic from entering a network.  The firewall essentially blocks traffic from getting inside a network, but an IDS is already inside the network ready to alert system administrators once it suspects an intrusion has occurred.

## Under what circumstances would you choose a network-based IDS over a host-based IDS?
- HIDS are resource intensive, so in the case of being constrained financially and not being able to afford additional hardware, I'd choose a NIDS.

## Name 3 major drawbacks of a NIDS?
- They don't prevent attacks - they just detect and alert.  I think of IDSs like the dogs that bark at strangers but walk up to them to lick them if they have food.  Second, they don't process encrypted packets. Lastly, they're prone to create many false positive alerts.

## Things I want to know more about
- I would like to learn how to setup, configure, and implement IDSs and IPSs.