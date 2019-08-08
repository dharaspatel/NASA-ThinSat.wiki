## Overview
Joe (a.k.a Cosmic DC) is the brain behind Burt (a.k.a Lt. Surge). It provides power and has downlink capability through the NSL Bus, which is provided to us by Twiggs and Virginia Commer. It has a real time clock that is used to trigger burn wires that release launchers, release gas for pyrolysis, and activate sensors. 

## Mission Requirements Covered
- [ ] Keep track of time without uplink
- [ ] Continuously check and calibrate time
- [ ] Provide 3.3V to all three satellites 
- [ ] Send back data collected from pyrolysis experiment

## Location and Timing
At assembly, the real time clock (DS3231) is turned on using a lithium ion coin cell battery. A file generated based on GMAT simulations containing forecasted latitudes, longitudes, and altitudes for given launch times is created. At launch, the rest of the PCB gets power from the 3.3&thinsp;V line coming from the NSL bus. The four photocells located on Joe (Cosmic D.C.) are used to calculate the time between every sunrise and sunset. This time is used in conjunction with the forecast file to both correct drift on the real time clock and deduce the satellite's location (see [Odometry](https://github.com/dharaspatel/NASA-ThinSat/wiki/Odometry)), allowing for more accurate time and location. 

## Event Triggering
The now known position is used to determine the state of the satellite. The state of the satellite determines what/if event is triggered. When the satellite is half an orbit away from the HUSIR radar located in Westford, Massachusetts, it enters the `LAUNCH` state and instructs Burt (Lt. Surge) to activate the launchers. When the satellite is in its antepenultimate moonless eclipse, it enters the `PYROLYSIS` state and instructs Burt (Lt. Surge) to activate the pyrolysis experiment.

## Melt Wires
The release mechanism of these experiments are controlled by nichrome melt wires. When activated by the ATMEGA, the melt wires will burn through 0.014&thinsp;in Kevlar thread (with a melt temperature of 600&thinsp;&deg;F) that compresses the springs in the rifled barrel launchers for the radar calibration experiment and contain the acetone in a double sealed container for the pyrolysis experiment. Testing showed that the optimal gauge and length of the melt wire to give consistent and reliable burning of the Kevlar thread is 34&thinsp;g and 8&thinsp;cm.

##Important Design Decisions
 