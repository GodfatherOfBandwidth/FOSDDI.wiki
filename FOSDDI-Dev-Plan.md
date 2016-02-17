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
***NOTE***-=> The people who write PHPIPAM must be some sort of super genius web/php devs!  The code for PHPIPAM is daunting at first but then, as you get into it ... it starts making sense.  I'm about 50% into the making sense phase. Half of it still seems like magic to me. <=-***/NOTE***

After more research I have come to the realization that this project may be possible to tackle within a fork of PHPIPAM alone.  No changes to Kea or BIND seem to be necessary ... I will be drafting an updated planning document soon that will go into more detail.

This is good news on many fronts!  If the Kea devs can add DB config backend support soon FOSDDI may finally begin to be able to take shape!