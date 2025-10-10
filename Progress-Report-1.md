# Progress Report 1

This week, we created a list of devices that we anticipate using for our project. This is what we believe we need:
* One laptop with Kali Linux installed. On this device, we will install all necessary software for attacking our mobile device. This may include tools like Bluesnarfer, BTScanner, and others.
*One Android mobile device with some data, such as photos, messages, or other content that an attacker may be interested in.

Additionally, we have documented more in depth steps for the first treatment we intend to carry out: bluesnarfing. The steps are outlined below:

0. Masquerade the MAC address of the attacker device to appear as a different device.
1. Discover bluetooth devices in the area. Seek out older devices, specifically our mobile device, which utilizes older versions of Bluetooth. This utilizes OBEX, which accepts connections without notification. This may involve using Bluesnarfer or BTScanner
2. Craft an unauthorized access request using bluetooth between the attacker device and the mobile device by abusing OBEX. 
3. Connect to the victim and run a script or hacking tool which is used to initiate the attack and the hacker can access and download stored contacts, SMS messages, calendar entries, call logs, emails, and even personal files.
4. View exfiltrated data from the attacker device.
