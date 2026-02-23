# Progress Report 3

## Attempting to connect

This trial was all about getting our first connection from the attacking machine to the target device. We were establishing the connection through CLI tools and through the GUI bluetooth panel on Kali Linux. We first used the GUI bluetooth connection panel, trying to establish a connection with our target device. We ran into issues with authentication; the target device would connect then disconnect after a few seconds. The connection wasn't stable between Kali and the target device. We managed to get a stable connection between both devices by accepting the connection on the target device and with the proper timing a connection was made. On the CLI side of establishing the connection, we used hcitool, a bluetooth connection module in Kali Linux. We only used the scan command to try and test its feasibility. See image below for command usage.

<img width="446" height="596" alt="image" src="https://github.com/user-attachments/assets/3a9c55c7-c3f3-420a-94fe-df3813221636" />

## Working with bluesnarfer

* Once we knew we could establish a connection, we focused our efforts on our first attack, Bluesarfing. This involved using the Kali Linux tool [bluesnarfer](https://www.kali.org/tools/bluesnarfer/), which was originally developed in the 2000’s. We encountered multiple errors with the tool and our devices, leading to a working session with a lot of troubleshooting. The image below shows some of the errors we encountered.

<img width="550" height="169" alt="image" src="https://github.com/user-attachments/assets/9f4abbf9-82da-4f9c-bed8-1e3e652d30e2" />

## Troubleshooting bluesnarfer

### Error 1: hci_read_remote_name

* One error code that was being thrown when attempting to run blue snarfer was “hci_read_remote_name”. Through the guidance of an article, we attempted to troubleshoot by creating a directory for the command to point to.

<img width="394" height="205" alt="image" src="https://github.com/user-attachments/assets/44a21593-6689-4566-ae81-3ce637c6ea43" />

Additionally we conducted a soft shutdown to possibly assist in building the connection via the hci tool scan. We also discovered that through the soft shutdown and disconnecting from the target device, we were able to conduct a scan and find our target device’s identity including MAC address.

<img width="467" height="497" alt="image" src="https://github.com/user-attachments/assets/c01c8edd-fec5-43b9-8f6f-77dfeb51c76a" />

### Error 2: RFCOMMCREATEDEV failed

* With the hci_read_remote_name error addressed, we could focus on our next issue. RFCOMM errors also came up during our testing of bluesnarfer. As shown in Image 2, the third line of output says “RFCOMMCREATEDEV, failed”. We ended up doing some research that helped us uncover that the tool has aged poorly over time. It appears that more modern devices are more secure than those of the time when this tool was developed, making it less and less applicable as technology evolves. One main reason for the lack of applicability of bluesnarfer is that modern devices have much better pairing and encryption protocols for bluetooth connections. Additionally, modern devices have improved hardware and bluetooth stacks, making devices less easy to discover than before [3](https://carlitobrigante.wordpress.com/2008/02/24/bluetooth-sniffer-with-bluebugger-bluesnarfer/). Even though the tool may be usable against legacy tech or other misconfigured hardware, it appears that it is not applicable to our Google Pixel 3. 

### Conclusion: bluesnarfer is outdated

* Although it may sound like an upset that bluesnarfer fails against modern hardware, we consider this to be a success. With our project, we are attempting to seek out bluetooth vulnerabilities and exploitable issues in hardware. The failure of bluesnarfer shows that modern technology has come a long way and can provide everyday users with some bluetooth security against malicious actors. It is worth noting that this is only our first attack of three. In at least one of the other attacks, we hope to succeed in order to provide a further understanding of the bluetooth security landscape and its faults. 


### References

The bluesnarfer tool can be found [here](https://www.kali.org/tools/bluesnarfer/)


We also used a few forums and articles to assist in troubleshooting and our overall conclusion:

* [1] troubleshootinghttps://www.linuxquestions.org/questions/linux-software-2/bluesnarfer-and-rfcomm-328184/ 

* [2] https://www.offensive-wireless.com/how-to-bluesnarf-devices/ 

* [3] https://carlitobrigante.wordpress.com/2008/02/24/bluetooth-sniffer-with-bluebugger-bluesnarfer/ 
