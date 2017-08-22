1. Download [visual studio community 2017 ](https://www.visualstudio.com/downloads/).
2. Build and deploy uwp-project and then debug it

In order to run the uploader you need to go the settings page and configure your nightscout url/api-key.
It also on the settings page that you can see the registred CNL and their parameters.
You can delete the CNL from here.

I have used Microsoft.Extensions.Logging for the logs. You can see the placement of the logs in the setting page.
I did not want to make too many external reference. So there is no reference to Microsoft Azure Services ex. insight, iot hub, power bi and so on..

But I plan to make use of those services in the near future.

Some screenshots:
You can start and stop the CNL/uploader at the top, where you also can see the latest status.
![Mainscreen](https://github.com/cfaagaard/CGM.NET/raw/master/Docs/MainScreen.png)

If you click on the status-icon to the left (or expand the hamburger menu) then you have the status screen (Showing test-data right now :-) ):

![´StatusScreen](https://github.com/cfaagaard/CGM.NET/raw/master/Docs/StatusScreen.png)

At the bottom you have the settings-screen. I have "blued" out my settings. 
![Settingscreen](https://github.com/cfaagaard/CGM.NET/raw/master/Docs/SettingScreen.png)