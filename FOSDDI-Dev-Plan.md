# FOSDDI Dev Plan
_*****This is a working document, it is not exhaustive.  There are things missing!!!*****_

_*****This document will be updated over time, please suggest changes if you think of any.*****_

## 1. Kea
1. add MYSQL configuration backend support
     1. determine DB and table layouts
          1. code necessary additions in Kea core
          2. http://git.kea.isc.org/~tester/kea/doxygen/d7/dc5/configBackend.html

## 2. BIND
1. write code to generate BIND config using  information from config DB
2. accept DDNS updates, etc. 
3. make an easy way to enable/disable recursion

## 3. PHPIPAM
1. write code to allow for GUI entry of necessary info for Kea
     1. a very good bit of this code is already in place, adding hooks to pull and push the information to the correct db/table will be the majority of the task
2. write code to allow for GUI entry of necessary info for BIND
     1. much of this info is already stored in the PHPIPAM DB, add info where necessary and sync with the correct db and table in the config DB
3. write code that can interface with Kea to take appropriate actions on config changes
4. write code that pulls current leases from Kea DB into GUI
5. write code that pulls info from BIND into GUI