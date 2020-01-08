To Do

1. Update fake-hw-clock to work with os logging.  I the event of a battery failure the computer clock time reverted back to the epoch.  It took several minutes to get a gps lock and update time.  This would generate time errors in analysis.

2. Update time scenarios around daylight savings time... make sure time logic accounts for time changes on global time zones.  This is no longer restricted to one or two time zones.

3. Create internal time server with pps or other methods described in GPSD documentation.

4. Update battery system to extended mission battery so that when power is lost there is a graceful switch over to battery power.

5. Create external gps logger separate from em-karpix-rtos
