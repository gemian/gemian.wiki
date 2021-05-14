### Premise
To help control the quality of the Gemian releases a standard set of test cases may be useful.
For UBPorts - the following document already exists https://gitlab.com/ubports/teams/qa/project-management/raw/master/QA-Plan-Template.ots

Please feel free to add any additional "standard" tests - clearly the longer the list, the longer a test run; but also the higher the quality.

### Test categories - 
1. Phone - basic calls in/out - Cosmo open/closed
2. Wifi - connections
3. Bluetooth - types of device
4. Camera - takes images etc
5. Apps - maybe check repositories / install few standard apps
6. Audio - loudspeaker, headphones, microphone
7. Messaging - SMS, MMS
8. Sleep/Suspend
9. Ports
***
### Test cases -
* 1A - Physical SIM, connection OK to network on powerup
* 1B - Physical SIM, make phone call (Cosmo closed), audio check
* 1C - Physical SIM, make phone call (Cosmo open), audio check
* 1D - Physical SIM, receive phone call (Cosmo closed), notification, audio check
* 1E - Physical SIM, receive phone call (Cosmo open), notification, audio check
* 1F - Physical SIM, receive phone call (no answer) - notification
* 1G - Physical SIM, Cosmo sleep, receive phone call - notification
* 1H - Physical SIM, Disable network, Enable network OK through UI's
***
* 2A - Wifi - search networks OK
* 2B - Wifi - add network OK
* 2C - Wifi - Cosmo sleep, recovery back online OK
* 2D - Wifi - Disable Wifi, Enable Wifi OK through UI's
***
* 3 - Bluetooth - TBC
***
* 4A - Camera - using app - take images (store OK, view OK)
* 4B - Camera - using app - take video (store OK, view OK)
***
* 5A - Apps - check standard repositories (apt update etc)
* 5B - Apps - install calendar app 
* 5C - Apps - TBC
***
* 6A - Audio - Check playback through loudspeaker
* 6B - Audio - Check playback through headphones, on disconnect check works through Cosmo again
* 6C - Audio - Check recording through microphone OK
***
* 7A - Messaging - Send SMS from Cosmo
* 7B - Messaging - Receive SMS (to Cosmo) - Notification
* 7C - Messaging - Send MMS from Cosmo
* 7D - Messaging - Receive MMS (to Cosmo) - Notification
***
* 8 - Sleep/Suspend - TBC 
***
* 9A - Ports - Battery charging (display, effect, speed) - left hand port (fast)
* 9B - Ports - Battery charging (display, effect, speed) - right hand port (slow)
* 9C - Ports - HDMI (special adapter) - right hand port - operation (TBC)
* 9D - Ports - USB C - LH - hubs - Ethernet, USB (mouse,keyboard)
* 9E - Ports - USB C - RH -> (TBC)
***





 
