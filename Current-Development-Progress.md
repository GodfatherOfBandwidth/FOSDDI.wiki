# Current Dev Progress of FOSDDI

I know that my little project is pretty much unknown, but on the off-chance that someone is interested and wants an update, here you go!

## PHPIPAM:

The devs have never responded to my repeated attempts to contact them.  Which is sad, they make an awesome product and I would love to work with them, even if it is in some small way.

As it stands it looks like I will be modifying PHPIPAM slightly (or heavily depending on how you look at it).  

Kea is getting a RESTful API!!!!! This makes this project SO much easier!  Before this announcement we were going to have to write complicated SQL statements and try to make sure we were not locking tables while the DHCP server was using them, and all kinds of SQL madness.  But now ... now all that is unnecessary!

Interacting with Kea just got a lot simpler and is only an HTTPS connection away.

We will still likely need to query the Kea DB for pulling the config from Kea into PHPIPAM but that is not a big deal.  Also as the API matures even that may not be necessary, we shall have to see.

## Kea:

***update***
Kea is getting a RESTful API in release 1.2, this is excellent news.
***/update***

This is what has stalled my development for so long.  Kea shows A LOT of promise!  Please don’t get me wrong, it is not a problem with Kea that has stopped me, but rather I am waiting for a specific feature to be implemented that would make my life MUCH easier for this project.

As it stands now almost every facet of the DHCP config can be stored in the DHCP database (reservations, dhcp options, lease times, etc.) EXCEPT subnet decelerations.  All subnets must be declared in a standard text file which is parsed when the program is started or kea is instructed to reload its config. I have an open feature request for the ability to declare subnets in the DB as well as using a text file.

My installation has ~3,000 subnets so managing that in a flat text file is a no-go for me.

I was hopeful that this last function would be introduced late 2016, but alas it was not.  However Kea 1.2 is supposed to support the ability to accept API calls that alter the running config which means I may be able to use this functionality in lieu of the subnets being in the kea DB.

I will be putting out a participation call in very soon after Kea 1.2 is released to get this project moving.

My goal is to have an alpha ready mid to late second quarter this year (June – August).

As always I am open to any questions or comments anyone may have.