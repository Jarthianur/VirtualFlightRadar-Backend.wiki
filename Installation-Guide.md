Requirements:
* GNU compiler g++ version 4.9 for target system
* GNU make
* installation of
  * NTPD
  * GPSD (and GPS utilities)
  * RTLSDR
  * OGN-rf/decode
  * APRSC
  * ADS-B receiver
  * all required steps can be found [here](https://github.com/rueckwaertsflieger/AMVR/wiki)

Build:
* Build on target system (e.g. RaspPi):
 1. copy project folder
 2. go into "bin" folder
 3. run "make"

* Build via cross compiler:
 1. copy project folder
 2. go into "bin" folder
 3. edit "sources.mk"
   * change "CXX" value to cross compiler path
 4. run "make"

Configure:
 * copy binary from "bin" and properties.conf to target directory<br>(if You want to change the directory)
 * enter appropriate values to properties.conf,<br>all parameters should be self explanatory
    
 * to run this immediately after boot:
  * edit "/etc/rc.local"
    * enter "./{path to binary} -c {path to config file} > {path to log file} &" before "exit 0"

* configure APRSC to run local:
  * edit Your config file (the one for ogn stuff)
    
      > APRS:<br>
{ Call="...";     # APRS callsign (max. 9 characters)<br>
  Server="localhost:14580"; #APRS Server<br>
} ;

  * edit Your aprsc config file
    * find "Uplink ... tcp ..." and comment out all those lines

