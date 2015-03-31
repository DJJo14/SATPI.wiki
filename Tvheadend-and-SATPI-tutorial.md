SSH in to your PI and Build SatPI as described.

* `git clone git://github.com/Barracuda09/satpi.git`
* `cd satpi/`
* `make`

Check if the dvb adapters are correctly loaded with,
* `ls /dev/dvb`
and get,
`adapter0`
else check `dmesg`, to see if there are any issues reported.

Run SatPI (as root)
* `sudo ./satpi`

Go to the webpage of SatPI, and check if it is running.
* http://ip.of.your.box:8875/

After a some time, tvheadend (from v3.9) webpage will get some thing like this. (but with "SatPI server ip.of.your.box" as name). Restart Tvheadend for triggering the discovery process.
![](https://tvheadend.org/attachments/download/2625/sat--ip.png)

* Create a 'dvb-t network' in 'Configuration->DVB Input->Networks'
* Assign the network to the adapter in 'Configuration->DVB Input->TV adapter', Networks
* Select a free port (on the tvheadend server) in 'UDP RTP Port Number (2 ports):' , for instance 4000
* If you have a slow adapter increase  'Next tune delay in ms (0-2000):'
* 'Force scan' in 'Configuration->DVB Input->Networks' and check status and log of tvheadend
* If scan was successful, Map channels in 'Configuration->DVB Input->Services'