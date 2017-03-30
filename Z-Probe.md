# Z Probe

## Overview

The Odin One MK1's auto bed leveling system uses an inductive sensor to probe the bed for accuracy.  This sensor detects accuracy by probing the aluminum heat bed in several locations creating a correction matrix.  This probe is powered by the 12v auxiliary bank of the control board and signals to the z-min end stop pins. 

The probe is standard equipment and has a functional power range of 6-36v— we use a voltage divider to limit the current draw of the probe, this process is described below. 

## Operation

### Wiring the probe

The probe itself has three color coded wires, they are as follows:

Blue | Black | Brown |
:-- | :--: | --: | 
Ground | Signal | +12v |



## Configuration

