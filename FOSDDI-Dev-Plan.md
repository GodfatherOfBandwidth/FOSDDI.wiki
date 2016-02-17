# FOSDDI Dev Plan
_*****This is a working document, it is not exhaustive.  There are things missing!!!*****_

_*****This document will be updated over time, please suggest changes if you think of any.*****_

## 1. Kea
1. MYSQL configuration backend support
     1. Kea Devs have agreed to add this feature in an upcoming release!!!!!
          1. This makes my life simpler in that I do not have to code the backend
          2. It does mean that I must wait for them ... Please don't take too long devs ... please : )
     2. DB and table layouts
          1. we will know more when the feature is added

## 2. BIND
1. No changes should be needed to BIND!

## 3. PHPIPAM
###NOTE###
The people who write PHPIPAM must be some sort of super genius web/php devs!  The code for PHPIPAM is daunting at first but then, as you get into it ... it starts making sense.  I'm about 50% into the making sense phase. Half of it still seems like magic to me.
###/NOTE###

1. write code to allow for GUI entry of necessary info for Kea
     1. a very good bit of this code is already in place, adding hooks to pull and push the information to the correct db/table will be the majority of the task
2. write code to allow for GUI entry of necessary info for BIND
     1. much of this info is already stored in the PHPIPAM DB, add info where necessary and sync with the correct db and table in the config DB
3. write code that can interface with Kea to take appropriate actions on config changes
4. write code that pulls current leases from Kea DB into GUI
5. write code that pulls info from BIND into GUI