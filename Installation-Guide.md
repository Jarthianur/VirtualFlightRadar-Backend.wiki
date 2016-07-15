Requirements:
* GNU compiler g++ version 4.9 for target system
* GNU make

Setup:
* install 
  * NTPD
  * (GPSD (and GPS utilities))
  * RTLSDR
  * OGN-rf/decode
  * APRSC
  * ADS-B receiver
  * all required steps can be found [here](https://github.com/rueckwaertsflieger/AMVR/wiki)
* build VFR-B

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
 1. copy binary from "bin" to target directory
 2. copy properties.conf to target directory
 3. enter appropriate values to properties.conf

 * to run this immediately after boot:
  * edit "/etc/rc.local"
    * enter "./{path to binary} -c {path to config file} > {path to log file} &" before "exit 0"

* configure APRSC to run local:
  * edit Your config file (the one for ogn stuff)
    
      > APRS:<br>
{ Call="...";     # APRS callsign (max. 9 characters)<br>
  Server="localhost:14580"; #APRS Server<br>
} ;

