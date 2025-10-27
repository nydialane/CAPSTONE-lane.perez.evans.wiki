# Progress Report 3

This week, we formally requested our devices from our email with Furkan in an ITS google form. We also updated our methodology to include our treatment steps from the past two progress reports. An updated methodology can be found below.

# Methodology (Updated)

## Methods and Experiments 
We intend to carry out 3 cyber attacks that exploit vulnerabilities in bluetooth devices and document our process and outcomes. The following content outlines our methodology:

## Experimental Environment
We will use at least one attacker device and one victim device for each test. We requested one laptop running Kali Linux and one Android mobile device. 

## Treatments
We will attempt each of the three following treatments, as outlined by our literature review:

### Bluesnarfing
0. Masquerade the MAC address of the attacker device to appear as a different device.
1. Discover bluetooth devices in the area. Seek out older devices, specifically our mobile device, which utilizes older versions of Bluetooth. This utilizes OBEX, which accepts connections without notification. This may involve using Bluesnarfer or BTScanner
2. Craft an unauthorized access request using bluetooth between the attacker device and the mobile device by abusing OBEX. 
3. Connect to the victim and run a script or hacking tool which is used to initiate the attack and the hacker can access and download stored contacts, SMS messages, calendar entries, call logs, emails, and even personal files.
4. View exfiltrated data from the attacker device.


### Bluesmacking
1. Hackers first use standard tools such as l2ping that come with the Linux Bluexutils package. 
2. The I2ping tool allows hackers to specify the packet length using several commands. As a result, Bluetooth-enabled devices are overwhelmed by the malicious demands of hackers, and victims are unable to operate the device. 
3. Attack atlas can interfere with the normal operation of the victim's device and even affect the performance of the device.

### Bluejacking
1. Attacker opens their contacts and creates a new contact.
2. The attacker does not save a name and number; rather they save the message in place of the contact and does not need to save a number (It is optional if they want to send a business card, they can save the number).
3. The attacker would scan for nearby Bluetooth devices.
4. The attacker would then share the contact with the Bluetooth device connected.
5. The message will reach the recipient and they will have no clue as to who had sent the message.


## Before Treatment
Prior to treatment, we will document the environment and devices that exist in our scenarios.

## After Treatment
We are unsure about what treatment will succeed and what will fail; regardless, we will document all findings from our environment. This will include devices used, attack success or failure, and recommendations for mitigating future attacks. 

## Useful Links
* https://www.geeksforgeeks.org/ethical-hacking/bluesmack-attack-in-wireless-networks/
* https://ntlap.hashnode.dev/bluetooth-hacking-exposed-uncovering-security-threats#bluetooth-basics
* https://www.geeksforgeeks.org/techtips/what-is-bluejacking/
