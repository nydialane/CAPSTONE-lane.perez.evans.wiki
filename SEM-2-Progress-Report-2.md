# Progress Report 2

## Configuring the Pi's Networking
We had some issues with networking for our Raspberry Pi. We could not get an address, meaning we couldn't download our tools. We ended up finding a guide [here](https://forums.raspberrypi.com/viewtopic.php?t=379475) that explains how to purging potentially faulty drivers, resetting your WiFi config, checking for correct drivers, reloading WiFi, and then reconnecting. From this point, we were able to connect to the Champlain Guest WiFi. This also involved adding the MAC address of our Raspberry Pi to the PSK network from an article found [here](https://support.gmhec.org/TDClient/46/cc-portal/KB/ArticleDet?ID=28).

## Installing Tools
* We used the following commands to update and upgrade our packages, as well as install/check to make sure we have our tools ready to go.
```
sudo apt update
sudo apt upgrade # this may take a while
reboot # this may not be necessary, but it's helpful for locking in your changes
sudo apt install bluez
sudo apt install bluesnarfer
sudo apt install macchanger
```
### Presentation 1
* We also have a presentation covering our work thus far for the semester. A link is available [here](https://docs.google.com/presentation/d/1PADHf_wCeQIC7rl8hryJfVVJz2u9WuvvjJFW6muUsOw/edit?slide=id.g3c7135072b7_0_205#slide=id.g3c7135072b7_0_205)

### Resources Used

The bluesnarfer tool can be found [here](https://www.kali.org/tools/bluesnarfer/)

The bluez tools pack can be found [here](https://www.kali.org/tools/bluez/)

The articles below will help guide our attack steps. 

[Bluesmacking](https://www.geeksforgeeks.org/ethical-hacking/bluesmack-attack-in-wireless-networks/)

[Other Attacks](https://pub.nexttechlabap.in/bluetooth-hacking-exposed-uncovering-security-threats#heading-bluetooth-has-become-infamous-for-its-colorful-range-of-named-attacks-each-targets-specific-weaknesses-in-device-configuration-protocol-design-or-user-behavior-while-some-attacks-are-more-annoying-than-dangerous-others-offer-full-remote-control-to-the-attacker)