Requirements:
* g++ compiler version 4.9

Setup:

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

