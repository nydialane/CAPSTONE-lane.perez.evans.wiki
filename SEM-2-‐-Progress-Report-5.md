# Progress Report 5

## Revisiting Attack 2

### Sending an APK File

Our group tried to use our bluetooth connection to attempt a Malware broadcast. Our malware of choice was an android based keylogger. It’s a fully developed .apk file, from a github repo that can be found here: https://github.com/ToolsForge/AndroidKeylogger/tree/main

The fully featured APK SpeedFX includes a real-time keylogger and integrated stealth mode, this stealth mode allows SpeedFX APK to hide itself from the mobile system making it undetectable. There's also an Auto restart mechanic built into SpeedFX APK in case of device shutdown or restart. Our first step was downloading the SpeedFX APK onto our attacking  device. Once downloaded, we used bluetooth capabilities to try and send the APK to our target device. This would be the first step in establishing a connection from our target device and attacking machine. Trying to send the file over resulted in an error with our attacking device. Checking our target device we didn't see a complete file transfer. This error persisted during two other attempts. 


<img width="502" height="490" alt="image" src="https://github.com/user-attachments/assets/7360c6cf-decb-4b0e-b998-a8792048f175" />


### Sending Text Files

Upon attempting to send the previously mentioned APK file, the Google Pixel blocked and wouldn’t allow the advancement of the file sending. With some [further research](https://android.stackexchange.com/questions/197406/file-transfer-works-only-with-specified-suffixes) we discovered that android devices will block suspicious files which include APK files. We attempted to override this security implementation by renaming the file to have a txt extension. This did allow for a successful file transfer but opened it in a non-executable way. 


<img width="621" height="362" alt="image" src="https://github.com/user-attachments/assets/0c2cea2d-25d4-445a-9f5e-2a726662164b" />


## Not Revisiting Attack 3

After discussion among the group, we decided not to revisit attack 3. We reviewed our work from progress report 4 and found that there was little to no room to improve. L2ping does not appear to be a viable tool against our target device and bluetooth connections that are overwhelming are simply closed by the target device. This leads us to believe that bluesmacking is no longer viable against our target.