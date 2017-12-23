Dump all our lessons learned here. Not intended for wiki release.
A separate "Troubleshooting for end users" document should be made.
***

Nesbitt had a few issues today, we were able to solve 2 of the 3. Here’s a rundown with some recommendations.

No Data on Dashboard

Their reported symptom was that “The CW01 is green, but nothing is on the dashboard"

Problem 1: MQTT Error

Turns out they didn’t have the “smallsat” index (they thought they did). I was able to track that down using Kibana. I was under the impression from Stefan that “smallsat” wasn’t required anymore, just the MAC addresses. I know we’re still telling everyone to enter “smallsat” - but I thought that error source had been dealt with.

Their data packets were visible on Kibana under the “MQTT_Error” filter.

"rawPayload”:
It isn’t clear to me if that is on the MQTT server configuration side or the Dashboard, but I suspect the MQTT Server.
```
"{\"GS\”:
	{\"SW01\”:
		 {\"Temperature(C)\":9.64,\"Humidity(%)\":37.94,\"Pressure(Pa)\":93264.77},
	\"CW01\”:
		 {\"RSSI\":-44,\"Chip ID\":10752179,\"MAC\":\"5C:CF:7F:A4:10:B3\”},
	\"Input\": {},
	\"Timestamp\”
		:{\"Created\":\"2017-12-14T18:51:09\”}
	}
}",
    "Error": "ValueError(u'Empty value passed for a required argument.',)”
```

Problem 2: MAC Address Registration

Then they had MAC address registration issues. It said their kit was already in use. I was able to eventually figure out that it was under their NOAA:Lead account, but that was 90% intuition and some lucky searching.

It would be very useful to have one of the following:
Some kind of management search tool that lets us (the troubleshooters) search for kits and data. Something to give us insight into the Dashboard
A simple “This MAC Address is already in use by ORGANIZATION: KIT NUMBER”

We’re already 1/3 of the way there on #2. That would have helped Nesbitt out a lot today, and it has the potential to eliminate a class of support calls/emails.

Problem 3: CR03 Radio Connection

They are still having CR03 connection issues. This is a little harder to troubleshoot. I think we could really use some better documentation regarding the expected behavior of the CR03s. If they are attached to a ground station, maybe they should push some kind of status out so we can see it on the Dashboard or on Kibana?

Otherwise we’re totally guessing.

They are seeing both radio modules power up with solid blue status LEDs and then the Ground Station CR03 never indicates a connection.

Troubleshooting steps in work:
Re-flash both CR03s to ensure they are using the same frequency. (and mark the chips!)
Try different connectors in case the data lines aren’t making good contact
Try new/different batteries/power source to make sure we aren’t starving one of the radios
(The Weather Sat can be powered by the USB module for testing)


The first 2 items should probably get kicked to NLS to look at and give comments. The last one is probably a combination of MEDO and NSL. MEDO should be able to provide the expected behaviors for the CR03.



***

Flashing the CW01 with the CR03 attached - probably a bad idea :)
