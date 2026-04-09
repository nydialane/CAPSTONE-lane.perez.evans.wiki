# Progress Report 4

## Attack 3 - Bluesmacking

### Attempt 1 - Manual commands
* We started this attack by using l2ping, which is the recommended tool for bluesmacking. Below is the history of the commands we used involving l2ping:

<img width="490" height="452" alt="image" src="https://github.com/user-attachments/assets/9d062877-da0d-4ca4-8bdf-02fcd367f2f5" />


* We wanted to see the limits of l2ping, which is part of why we ran it multiple times. We changed the amount of bytes to see how many bytes would cause an issue with the attack. We found that 640 bytes was the maximum. 
* We also used various flags when testing l2ping. -f floods the box, -r attempts recursive pings, and -v was unsuccessful. 
* Although l2ping successfully pinged our target device, we did not see any issues with the devices ability to perform. We tested this by viewing a livestream on Youtube from the target device and then running l2ping from our attacker device. The livestream was still fully available during the l2ping. With this in mind, we went online to try to find a script that would potentially give us better results.

### Attempt 2 - Script from crypt0b0y
* We found a script [available here](https://github.com/crypt0b0y/BLUETOOTH-DOS-ATTACK-SCRIPT) which had some instructions and context for a bluesmacker tool. This tool also utilized l2ping and specific flags. We used the following commands to prep our box for the script:
```
sudo apt update
sudo apt install python3
sudo git clone https://github.com/crypt0b0y/BLUETOOTH-DOS-ATTACK-SCRIPT.git
cd BLUETOOTH-DOS-ATTACK-SCRIPT/
python3 Bluetooth-DOS-Attack.py
```
* The script executed properly and allowed us to set up an l2ping against our target device with a package size of 600 and with however many threads we wanted. We decided to use 1000 for our first attempt. The screenshot below shows those options:


<img width="410" height="191" alt="image" src="https://github.com/user-attachments/assets/498f0f79-9c41-4b1b-a211-2cc41859384a" />


* Eventually, the connection created by l2ping was broken, which suggests that bluesmacking may not be viable. The screenshot below shows successful pings, followed by a “connection reset by peer” message indicating that the target device closed the connection:


<img width="496" height="401" alt="image" src="https://github.com/user-attachments/assets/539a1112-ff3a-4667-bc5b-5f06e314bb54" />


* The failed messages suggest that l2ping may not be sufficient as a tool for bluesmacking.

## Next Steps
* At this stage, we have two main goals. We want to continue to attempt our bluesmacking attack and we want to optimize our bluejacking attack. We will continue to assess our options for bluesmacking and we will consider sending over a more malicious file from our attacker to our target.
