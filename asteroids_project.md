# Installation and Virtual Environment
-Create a new uv project on your computer
uv init --no-package --python 3.13 your-project-name
cd your-project-name

# Examples of using groups
```python
# Create a new empty group called my_group:
my_group = pygame.sprite.Group()

# Add all future instances of a Player class to two different groups (group_a) and (group_b)
# Player is the name of the class, not an instance of it
# This must be done before any Player objects are created
Player.containers = (group_a, group_b)

# You can loop over the sprites in a group, just like any other collection in Python,
# and call a method on each one. For example, to update every sprite:
for sprite in group:
    sprite.update(dt)

# Pygame's Group class comes with a convenient shortcut for that loop:
group.update(dt)
```
# Collisions
- Detecting a collision between two circles:
1. Calculate the distance between the center of the two circles: "distance"
2. Calculate the radius of each circle: r1 and r2
3. If distance is less than or equal to r1 + r2, the circles are colliding. If not, they aren't.
