[Source code](https://github.com/KevinCox0427/Angular-Arcade-Hockey) \
[Live code sandbox](https://codesandbox.io/p/sandbox/angular-arcade-hockey-tfffm5)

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

**Dev Notes:** \
FINALLY. That was by far the most complicated algorithm I’ve ever implemented, the algebra and trigonometry were really intense. I originally tried to do so by performing 1-D elastic collisions for the X and Y velocities, calculating how many degrees a reflection across the perpendicular angle of the opposing surface would be, and then rotating the vectors by that amount. I did get this working and the scalar quantities were correct, however it didn’t account for the masses of the objects and how that influences the vector’s direction. I realized I should have just rotated the vectors such that the surface angles they were colliding with are parallel to the x-axis, perform the collision, negate the one value for a reflection across a 90-degree perpendicular, and then rotate them back. Once I started to research that, I immediately came across the simplified solution for this at the bottom of [this Wikipedia article](https://en.wikipedia.org/wiki/Elastic_collision#Two-dimensional_collision_with_two_moving_objects). You a real one for that Wikipedia.

---
