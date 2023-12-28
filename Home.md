- in the first moves just go down
  - maybe start scanning with type 3
  - turn on light when we have visible creatures

- use infos about foe (score, scans,???)

- checkout lost games for more ideas

- Think about number and position of monsters.
  - Maybe go to surface earlier depending on the number of monsters

- write function to dump all information to the console

- Choose creature to scan by position of drone and radar blip
  - if creature is already left it should hunt for creature near to it

- when my scanlist is empty help the other drone [DONE]

- creatureToScanFromInitialScanList [DONE]
  - not saved scans
  - not scans in drone scan
  - only creatures on screen


- Display list of creatures to hunt next [DONE]

- Only turn light on when you are in habitat zone of creature [DONE]

- drohne should surface if they have scanned all creatures of one kind [DONE, but useless]
  - id scans in drohnes (unsaved) and remaining creatures (on screen, but not scanned) fill all creaturs of one kind

- try to reduce SECURITY_DISTANCE to pass close to the monsters and be faster [DONE, 




+ Determine next creature to scan
  if there is no next creature
    go to surface
+ calculate next position
+ check if next position is safe
  if yes move
  if not avoid monster


I know where the monster is VisibleCreature.creaturePosition
I know where the monsters target position is (creaturePosition + creatureVelocity)

I know where the drone is dronePosition
I know where the drone is moving to searchPosition

if there are no monsters visible the drone moves to searchPosition
if there are monsters visible the drone must stay away from them > 500u
- the moving position must be > 500u away from the monster target position

The drone can move to searchPosition, as far as it stays outside the 500u around the monster


Monster is visible light + 300u
=> Monster can be detected via checking visible creature and radar

Avoid to get drone in emergency mode
if drone leave emergency mode, start search again
=> this should happen automatically, because each turn the drone starts again in SEARCH mode

Use light only in habitat zone of next creature




type	Y min	Y max   Y middle
   	0	2500	5000    3750 -/+ 800 => 2950 - 4550
   	1	5000	7500
   	2	7500	10000
	
Drone
maxSpeed 600u
sinkSpeed 300u	
scanLightDistance: 800u => recharge 1 point
scanPowerLightDistance: 2000u => drain by 5 points
maxBattery: 30

surface <= 500


Drone
STATE: SEARCH

STATE: SURFACE

Der RadarBlick enthält alle Kreaturen und zeigt an in Wochen Quadraten sie von der Drohne aus sind.


+ Die Drohen beginnt im SEARCH 


+ Es werden zuerst die Kreaturen gesucht die in der geringsten Tiefe sind. Es werden keine Kreaturen gesucht, die bereits von der Drohne gescannt wurden oder die schon gescannte 

+ In die Richtung in eine Quadraten wir diagonal gefahren.

+ Sobald eine Kreatur im Scanspeicher der Drohne ist wird zur Oberfläche aufgetaucht. => SURFACE
+ Wenn die Oberfläche erreicht ist wird wieder gesucht. => SEARCH


Scenario 1
==========
RadarBlip(droneId=0, creatureId=4, radar=BL)
RadarBlip(droneId=0, creatureId=5, radar=BR)
RadarBlip(droneId=0, creatureId=6, radar=BR)
RadarBlip(droneId=0, creatureId=7, radar=BR)
RadarBlip(droneId=0, creatureId=8, radar=BR)
RadarBlip(droneId=0, creatureId=9, radar=BL)
RadarBlip(droneId=0, creatureId=10, radar=BR)
RadarBlip(droneId=0, creatureId=11, radar=BR)
RadarBlip(droneId=0, creatureId=12, radar=BR)
RadarBlip(droneId=0, creatureId=13, radar=BR)
RadarBlip(droneId=0, creatureId=14, radar=BR)
RadarBlip(droneId=0, creatureId=15, radar=BR)
RadarBlip(droneId=0, creatureId=16, radar=BL)
RadarBlip(droneId=0, creatureId=17, radar=BR)

RadarBlip(droneId=2, creatureId=4, radar=BL)
RadarBlip(droneId=2, creatureId=5, radar=BR)
RadarBlip(droneId=2, creatureId=6, radar=BL)
RadarBlip(droneId=2, creatureId=7, radar=BR)
RadarBlip(droneId=2, creatureId=8, radar=BR)
RadarBlip(droneId=2, creatureId=9, radar=BL)
RadarBlip(droneId=2, creatureId=10, radar=BL)
RadarBlip(droneId=2, creatureId=11, radar=BR)
RadarBlip(droneId=2, creatureId=12, radar=BL)
RadarBlip(droneId=2, creatureId=13, radar=BR)
RadarBlip(droneId=2, creatureId=14, radar=BL)
RadarBlip(droneId=2, creatureId=15, radar=BR)
RadarBlip(droneId=2, creatureId=16, radar=BL)
RadarBlip(droneId=2, creatureId=17, radar=BR)



Scenario 2
==========
RadarBlip(droneId=1, creatureId=4, radar=BR)
RadarBlip(droneId=1, creatureId=5, radar=BL)
RadarBlip(droneId=1, creatureId=6, radar=BL)
RadarBlip(droneId=1, creatureId=7, radar=BL)
RadarBlip(droneId=1, creatureId=8, radar=BL)
RadarBlip(droneId=1, creatureId=9, radar=BR)
RadarBlip(droneId=1, creatureId=10, radar=BL)
RadarBlip(droneId=1, creatureId=11, radar=BL)
RadarBlip(droneId=1, creatureId=12, radar=BR)
RadarBlip(droneId=1, creatureId=13, radar=BL)
RadarBlip(droneId=1, creatureId=14, radar=BL)
RadarBlip(droneId=1, creatureId=15, radar=BL)
RadarBlip(droneId=1, creatureId=16, radar=BL)
RadarBlip(droneId=1, creatureId=17, radar=BL)
RadarBlip(droneId=1, creatureId=18, radar=BL)
RadarBlip(droneId=1, creatureId=19, radar=BL)
RadarBlip(droneId=1, creatureId=20, radar=BL)
RadarBlip(droneId=1, creatureId=21, radar=BL)

RadarBlip(droneId=3, creatureId=4, radar=BR)
RadarBlip(droneId=3, creatureId=5, radar=BL)
RadarBlip(droneId=3, creatureId=6, radar=BR)
RadarBlip(droneId=3, creatureId=7, radar=BL)
RadarBlip(droneId=3, creatureId=8, radar=BL)
RadarBlip(droneId=3, creatureId=9, radar=BR)
RadarBlip(droneId=3, creatureId=10, radar=BL)
RadarBlip(droneId=3, creatureId=11, radar=BR)
RadarBlip(droneId=3, creatureId=12, radar=BR)
RadarBlip(droneId=3, creatureId=13, radar=BL)
RadarBlip(droneId=3, creatureId=14, radar=BL)
RadarBlip(droneId=3, creatureId=15, radar=BR)
RadarBlip(droneId=3, creatureId=16, radar=BR)
RadarBlip(droneId=3, creatureId=17, radar=BR)
RadarBlip(droneId=3, creatureId=18, radar=BL)
RadarBlip(droneId=3, creatureId=19, radar=BR)
RadarBlip(droneId=3, creatureId=20, radar=BL)
RadarBlip(droneId=3, creatureId=21, radar=BR)