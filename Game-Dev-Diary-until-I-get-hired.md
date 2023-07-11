&nbsp;

## [Source code](https://github.com/KevinCox0427/Angular-Arcade-Hockey) | [Live code sandbox](https://codesandbox.io/p/sandbox/angular-arcade-hockey-tfffm5)

&nbsp;

# Day 1: 07/06/23

**Today I:**
* Updated the elastic collision algorithm for the physics engine from 1-D to 2-D

---

**To-Dos:**
* Need to debug since the collision detection calculates anticipated collisions for each frame, not at the actual frame they occur. This can result in some pretty unexpected behavior, like the collision being performed twice or the objects getting stuck and separating at insane velocities.

---

**Roadblocks:**
* I’m unsure how to handle inter-frame positioning if multiple collisions occur on the same object in 1 frame. It seems like I’d have to figure out which one happens first and then do it in that order, which sounds like a ton of nested looping.

---

**Notes:**\
FINALLY. That was by far the most complicated algorithm I’ve ever implemented, the algebra and trigonometry were really intense. I originally tried to do so by performing 1-D elastic collisions for the X and Y velocities, calculating how many degrees a reflection across the perpendicular angle of the opposing surface would be, and then rotating the vectors by that amount. I did get this working and the scalar quantities were correct, however it didn’t account for the masses of the objects and how that influences the vector’s direction. I realized I should have just rotated the vectors such that the surface angles they were colliding with are parallel to the x-axis, perform the collision, negate the one value for a reflection across a 90-degree perpendicular, and then rotate them back. Once I started to research that, I immediately came across the simplified solution for this at the bottom of [this Wikipedia article](https://en.wikipedia.org/wiki/Elastic_collision#Two-dimensional_collision_with_two_moving_objects). You a real one for that Wikipedia.

&nbsp;
&nbsp;

# Day 2 - 07/07/23

**Today I:**
* Fixed the 2-D elastic collision algorithm, movement is now very smooth.
* Added the ability to switch players.
* Added a puck to the game.
* Other small bug fixes and UI updates.
* Started upgrading the hitboxes from spheres to polygons.

---

**To-Dos:**
* Complete the polygonal hitboxes and collision detection so that the players can have a hockey stick.

---

**Roadblocks:**
* None anymore.

---

**Notes:**\
The 2-D collision algorithm just had a typo. I’m silly goofy like that.

---

&nbsp;
&nbsp;

# Day 3 - 07/09/23

**Today I:**
* Upgraded the hitbox detection to polygons using the separating axis theorem.
* Started to calculate the point of contact with the separating axis theorem.
* Wrote unit tests for these implementations.

---

**To-Dos:**
* Complete the point of contact calculation to finally be done with the physics engine.

---

**Roadblocks:**
* None

---

**Notes:**\
All this trigonometry is making my brain rot.

---

&nbsp;
&nbsp;

# Day 4 - 07/10/23

**Today I:**
* Continued point of contact calculations with the separating axis theorem. It’s successfully returning normalized contact and tangent angles, just need to implement it in the actual game.
* Added the ability for multiple hitboxes on one object.

---

**To-Dos:**
* Need to optimize the runtime since it’s starting to get choppy. I think the multiple hitboxes were too much O complexity, but I feel like it shouldn't be. I think it might be that I should be using direct access properties with JS since it’s a quirked up language.

---

**Roadblocks:**
* None

---

**Notes:**\
Couldn’t get a significant amount done today because I was applying to a lot of jobs and had stuff to do.

---
