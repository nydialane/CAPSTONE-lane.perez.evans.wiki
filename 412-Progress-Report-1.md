# 412 Progress Report 1

## Hardware 
The image below shows the hardware we have acquired for our project. It includes a Google Pixel 3 from the Leahy Center, a Raspbery Pi 4 Model B from Furkan, and HDMI cable, and a USB/Micro SD card reader for burning an ISO onto the provided Micro SD Card. In addition to the items below, we also have other necessary equipment like a USB Mouse, USB Keyboard, Monitor, and a power cord.
<img width="1289" height="574" alt="image" src="https://github.com/user-attachments/assets/8b08eea7-eb62-40c4-8cc3-11f4fd7aaf65" />

## Burning the ISO to the Micro SD
We first grabbed the proper Kali image that's compatible with our Raspberry Pi. The version used is the ARM image and we downloaded the Raspberry Pi 3, 4, 400, 5 and 500 (64 -bit). The image we used, as well as other ARM images from Kali, is available [here](https://www.kali.org/get-kali/#kali-arm)

<img width="621" height="510" alt="Screenshot 2026-02-01 at 8 40 17 PM" src="https://github.com/user-attachments/assets/01251b13-4aef-4466-8786-8142951f0687" />

Next we had to then flash this ISO onto our Raspberry Pi. We used balenaEtcher to achieve this, which is available from their website [here](https://etcher.balena.io/). After installing balena, we loaded the ISO image from our downloads and inserted our USB device with the MicroSD card that will become our boot drive. After confirming the right drive was selected, we flashed the drive/MicroSD card and waited for the process to complete. 

<img width="621" height="368" alt="Screenshot 2026-02-01 at 8 40 55 PM" src="https://github.com/user-attachments/assets/d91385ee-0eb6-464a-8804-562bbf3c2d68" />

After the flash had completed, we followed the CLI installation wizard to install Kali Linux on the Raspberry Pi. Below shows the installation process completed as the Raspberry Pi booted. 

<img width="759" height="907" alt="Screenshot 2026-02-01 at 8 56 36 PM" src="https://github.com/user-attachments/assets/4a6a4a1a-dfca-47f0-9ffe-9da0ebccf579" />



### Resources Used

The flash tool can be found [here](https://etcher.balena.io/)

The ISO can be found [here](https://www.kali.org/get-kali/#kali-arm)