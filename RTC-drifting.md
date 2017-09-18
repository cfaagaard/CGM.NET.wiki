I tried a different route for the testing of RTC-drift. Just to get a sense of the drifting-"issue" for the RTC on the pump.

Instead of a network atomic clock I just used the localtime on the raspberry pi (with windows iot core).
Windows iot core should sync the time on boot with NTP service. So it should be fairly accurate.
Again I am not looking into milliseconds testing here. Just getting a feeling....

So I used my logfiles for the test.

I got two logfiles; 13-07-2017 and 17-09-2017 (66 days). Got the bytes for the pumptime-reading and the timestamp in the logfile (local time for reading).
So the first log-file (A) I got the following:
* Localtime: {13/07/2017 00.05.58}
* Pumptime : {13/07/2017 00.10.14}
* PumpRtc	  : 0xbb, 0x4d, 0x40, 0x84
* PumpOffset: 0x2b, 0x29, 0xb9, 0x9c


Second log-file (B) I got:
* Localtime: {17/09/2017 06.23.28}
* Pumptime : {17/09/2017 06.25.03}
* PumpRtc	  : 0x38,0xaa,0x97,0x84
* PumpOffset: 0x87,0x27,0xb9,0x9c

The difference between A and B in seconds:
* Localtime (A-B): 5.725.050
* Pumptime (A-B) :  5.724.889
* PumpRtc (A-B)  :  5.725.309

"The drifting issue" in seconds:
* Local-PumpTime: 161
* Local-pumpRtc : -259 (3,9 seconds per day)


Got a third logfile from 01-06-2017 and compared it to 17-09-2017 (108 days). "The drifting issue" in seconds:
* Local-PumpTime: 4  (hhmmmm???)
* Local-pumpRtc : -423 (3,9 seconds per day)

Conclusion: it seems there is about 4 seconds drifting per day for the RTC (it is a very iissshhh conclusion)
