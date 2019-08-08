## Overview
Joe (a.k.a Cosmic DC) is the brain behind Burt (a.k.a Lt. Surge). It provides power and has downlink capability through the NSL Bus, which is provided to us by Twiggs and Virginia Commer. It has a real time clock that is used to trigger burn wires that release launchers, release gas for pyrolysis, and activate sensors. 

## Mission Requirements Covered
- [ ] Keep track of time without uplink
- [ ] Continuously check and calibrate time
- [ ] Provide 3.3V to all three satellites 
- [ ] Send back data collected from pyrolysis experiment

## Location and Timing
At assembly, the real time clock (DS3231) is turned on using a lithium ion coin cell battery. A file generated based on GMAT simulations containing forecasted latitudes, longitudes, and altitudes for given launch times is created. At launch, the rest of the PCB gets power from the 3.3V line coming from the NSL bus. Forecast.dat is then used to calibrate the real time clock, thus correcting the drift that is likely to occur as it sits after assembled. The four photocells located on Joe (Cosmic D.C.) are used to calculate the time between every sunrise and sunset. This time is used to update forecast.dat, allowing for more accurate time and location. 

## Event Triggering
The now known position is used to determine the state of the satellite. The state of the satellite determines what /if event is triggered. When the satellite is in LAUNCH state, it means Burt is half an orbit away from the HUSIR radar located in Westford, Massachusetts. When the satellite is in PYROLYSIS state, it means it is in a moonless eclipse and at an altitude less than 120km. 

## Melt Wires
The release mechanism of these experiments are controlled by nichrome melt wires. When activated by the ATMEGA, the melt wires will burn through 0.014'' Kevlar thread (with a melt temperature of 600F) that compresses the springs in the rifled barrel launchers for the radar calibration experiment and contain the acetone in a double sealed container for the pyrolysis experiment. Testing showed that the optimal gauge and length of the melt wire to give consistent and reliable burning of the Kevlar thread is 34g and 8cm.

##Important Design Decisions
 