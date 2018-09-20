In order to use the application on a Raspberry PI 3 you need to:

1. Install Windows Iot on the Raspberry PI ([See instruction here](https://developer.microsoft.com/en-us/windows/iot/getstarted)) and get it on your network.

2. Install Visual studio 2017 on a Windows 10 PC ([See instruction here](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio))

3. Download project as Zip-file and unpack it.

4. Open project in visual studio 

5. In the beta-version you need to put in your nightscout-url / api-secret key in the code (CGM.Console.UWP project)
- configuration-options is coming

6. deploy project from visual studio to your raspberry Pi. [See instruction here](https://developer.microsoft.com/en-us/windows/iot/docs/appdeployment)

7. Restart the Raspberry Pi.

8. Insert the CNL (Contour Next Link) in the USB in the Raspberry Pi. The CNL should be paired with the pump beforehand. [See instruction here](https://www.medtronicdiabetes.com/customer-support/minimed-670g-system-support/connecting-meter)

9. The upload process starts when you insert the CNL. And is repeated every 5 minutes.
- you can see logs via the localstate-directory for the application. Path is something like this: User Folders \ LocalAppData \ a6892ffb-3119-4acd-b263-574bf1f41c0a_1.0.0.0_arm__6atmpcvjzh8r2 \ LocalState 


Other links:

[MiniMed 630G System](https://www.medtronicdiabetes.com/customer-support/minimed-630g-system-support)

[MiniMed 670G System](https://www.medtronicdiabetes.com/customer-support/minimed-670g-system-support)
