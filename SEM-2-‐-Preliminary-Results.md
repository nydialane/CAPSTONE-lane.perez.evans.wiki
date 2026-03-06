# Preliminary Results

## Setup

* To briefly summarize, our environment includes the following items:
One Raspberry Pi 4 Model B
This device is running Kali Linux and has bluetooth hacking tools installed, including the bluez package, the bluez-tools package, and bluesnarfer. We are borrowing this device from Furkan.
One Google Pixel 3
This device has little to no changes made to it. We got this device from the IoT team at Leahy.

## Attempting to Connect
* Initially, we had issues with connecting our devices over bluetooth. We attempted to use both the GUI and CLI on the Raspberry Pi to initiate a connection, but we encountered problems with the connection staying active for more than a few seconds. We ended up getting a stable connection after accepting the connection on both devices, which came down to an issue with timing. Once we accepted connections at the same time, things worked properly. 

## Attack 1 - Bluesnarfer
* Once we knew we could establish a connection, we focused our efforts on our first attack, Bluesarfing. This involved using the Kali Linux tool bluesnarfer, which was originally developed in the 2000’s. We encountered multiple errors with the tool and our devices, leading to a working session with a lot of troubleshooting. The image below shows some of the errors we encountered.

<img width="492" height="150" alt="image" src="https://github.com/user-attachments/assets/2a19f45f-1c7a-4850-b141-ec4b19b06d5f" />

* One error code that was being thrown when attempting to run blue snarfer was “hci_read_remote_name”. Through the guidance of an article, we attempted to troubleshoot by creating a directory for the command to point to. Additionally, we conducted a soft shutdown to possibly assist in building the connection via the hci tool scan. We also discovered that through the soft shutdown and disconnecting from the target device, we were able to conduct a scan and find our target device’s identity including MAC address.
* With the hci_read_remote_name error addressed, we could focus on our next issue. RFCOMM errors also came up during our testing of bluesnarfer. The third line of output says “RFCOMMCREATEDEV, failed”. We ended up doing some research that helped us uncover that the tool has aged poorly over time. It appears that more modern devices are more secure than those of the time when this tool was developed, making it less and less applicable as technology evolves. One main reason for the lack of applicability of bluesnarfer is that modern devices have much better pairing and encryption protocols for bluetooth connections. Additionally, modern devices have improved hardware and bluetooth stacks, making devices less easy to discover than before. Even though the tool may be usable against legacy tech or other misconfigured hardware, it appears that it is not applicable to our Google Pixel 3.

## Attack 2 - Bluejacking
* After conducting our work with bluesnarfing, we moved to our next attack, bluejacking. This attack involves an attacker sending a message in the form of a file, contact card, or other popup on a target. For our attack, we decided to go the route of sending a file over bluetooth. For this, we created a file called file.txt. This file could be any name, such as “YouveBeenHacked” or something else that grabs the attention of a target. 
* In order to send the file, we made sure we had the correct tools installed by running `sudo apt install bluez blueztools`. This installed the blueztools package, which is not necessarily the same as the bluez package. With the new set of tools installed, we ran `bt-obex -p MAC:ADDRESS:OF:OUR:TARGET:DEVICE /path/to/file.txt`. The command can be seen in the image below.


<img width="372" height="136" alt="image" src="https://github.com/user-attachments/assets/9caed81e-cf13-4526-b0c1-2b6f8b686fba" />


* With the file in `Waiting…` status, we examined our target device and had a popup as seen in the images below.


<img width="278" height="424" alt="image" src="https://github.com/user-attachments/assets/cf012adf-5677-4ee8-976f-801159b082fe" />

<img width="269" height="291" alt="image" src="https://github.com/user-attachments/assets/a6d698ab-1f68-469e-8a12-8ab3545da2f8" />


* This shows that our bluejacking attack was a success! This file has a simple message to the target device that says “hello”, but this could be a malicious script or have a malicious name suggesting that the target device has been compromised. Regardless, this demonstrates the capability of bluejacking as an attack against a semi-modern device with a relatively inexpensive attacker device.

## Next Steps
* The remainder of our project is to continue the work we have and finalize our attacks. We intend to refine our process for our Bluejacking attack if possible. This may look like sending over actual malicious scripts or other potentially malicious files. Additionally, we are looking forward to attempting and finalizing our remaining attack, Bluesmacking. This attack will act as a form of DoS over bluetooth, which will attempt to overwhelm our target with traffic until it forces the target to be unusable. Following these attacks, we intend to document our findings and report back through our future progress reports and presentations. We also are excited to come up with defensive tactics that can help prevent users mitigate and reduce their susceptibility to known bluetooth attacks. 
