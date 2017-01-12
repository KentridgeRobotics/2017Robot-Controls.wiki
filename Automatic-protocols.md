Propose two automatic protocols, which may be used either in the autonomous phase or as "macros" in teleop.

* Load a gear

Once the robot is in the right neighborhood, have a protocol that can automatically navigate to the gear lift and load the gear.

* Shoot a basket

Once the robot is in the right neighborhood, a protocol that will navigate to the "optimal" position to shoot a basket, and then take one or more shots.


Sensor software for implementing these protocols

* Find the range and direction to the lift in a camera image
* Find the range and direction to the basket in a camera image

Controls for the protocols
* Place a gear 



`while angle to gear lift > some epsilon`

`    turn toward gear lift`

`while distance to gear lift > epsilon`

`    move towards gear lift`

`drop off gear (a sequence of steps)`

Experimentation

* What is the "optimal" range to the basket for the shooter?
