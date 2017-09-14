In order to use the application on a Raspberry PI 3 you need to:

1. Install Windows Iot on the Raspberry PI ([See instruction here](https://developer.microsoft.com/en-us/windows/iot/getstarted)) and get it on your network.

2. Install Visual studio 2017 on a Windows 10 PC ([See instruction here](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio))

3. Download project as Zip-file and unpack it.

4. Open project in visual studio and deploy project from visual studio to your raspberry Pi. [See instruction here](https://developer.microsoft.com/en-us/windows/iot/docs/appdeployment)

5. Restart the Raspberry Pi.

6. Use the "Windows Iot remote client" to connect to your Raspberry Pi ([Get it here](https://www.microsoft.com/en-us/store/p/windows-iot-remote-client/9nblggh5mnxz))

7. In the application go to the settings page (in the menu, bottom left). In the Upload section, enter your Nightscout url and secret api key in the settings

8. Insert the CNL (Contour Next Link) in the USB in the Raspberry Pi. The CNL should be paired with the pump beforehand. [See instruction here](https://www.medtronicdiabetes.com/customer-support/minimed-670g-system-support/connecting-meter)

8. Start the sync-process on the main page, top left ("Sync status (on/off)"). 

Other links:

[MiniMed 630G System](https://www.medtronicdiabetes.com/customer-support/minimed-630g-system-support)

[MiniMed 670G System](https://www.medtronicdiabetes.com/customer-support/minimed-670g-system-support)
