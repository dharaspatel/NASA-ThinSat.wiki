There are two missions to occur on Lt. Surge, pyrolysis and radar calibration. The radar calibration project consists of four payloads being launched at at least 10 rpm at precise times so that a ground radar can detect objects of known sizes. 

## Launchers


### Previous Design

Two options were previously explored by the Fall 2018 Class, a rifled tube launcher and a geared system. Each system had issues which made them not able to be used in our final system.

#### Rifled Tubes
The Previous rifled system was too large to fit in a thin sat and didn't use the available space well. In addition, the initial velocity upon launching was above the acceptable maximum.

#### Geared System


### New Designs 

#### Rifled Tubes

#### Geared System



## Pyrolysis

### Mechanical

To store the acetone for several months and then release it within a few seconds, we designed a box with a lid and two seals made out of viton O-rings. The lid is held down by kevlar strings, four permanent ones on one side and two separately-actuated meltwire ones on the other. When the meltwires trigger, a linear spring inside the chamber pushes the lid off to the side with the intact strings, and the acetone is exposed to the cold lifeless vacuum of space.

### Odometry

The pyrolysis experiment is supposed to take place on the antepenultimate and penultimate nights, to ensure that it takes place at the lowest altitude possible without risking the satellite deorbiting before it is done. As it turns out, this is easily done simply by taking note of the length of the previous orbit. The satellite records the sunset-to-sunset length of each orbit and compares that length to the one before it. If the change in orbit length between the last orbit and the orbit before last is less than or equal to 363.5&thinsp;s minus 0.0704 times the length of the last orbit, then that orbit must have been the antepenultimate one. It thus concludes that it is in the end days and commences the pyrolysis experiment at the next available opportunity, and then again at the opportunity after that.

There is about an 8% chance that that triggers one orbit too soon, but this is in line with the spirit of the mission of the requirement, which is to get the experiment in as low an altitude as possible. See [explore_deorbit.py](https://github.com/dharaspatel/NASA-ThinSat/blob/master/Programming/location_timing/explore_deorbit.py) for graphs and origins of that calculation.