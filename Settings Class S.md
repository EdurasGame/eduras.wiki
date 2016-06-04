The S class
==================

Eduras? is a fast paced game where gameplay details matter. Making little change in some values can have a huge impact on the game experience, e.g. the movement speed, the power of items, etc. In order to retain flexibility and maintainability we create the S class. This class holds a lot of static values that should remain unchanged within a match. For example, a weapon w's basic cooldown is wc. Then S should have an attribute w\_basic\_cooldown holding the value wc and w's actual cooldown is an attribute in the w class and is calculated by w\_basic\_cooldown +/-/\* some powerup/item's effect. That w\_basic\_cooldown should not! be 'final' since the user shall be able to modify these settings on the server to find optimal/fairest settings. You as a programmer should reflect carefully whether there is values in your code that should better be extracted to the S class either for structural reasons or for functional reasons or both. If you are not sure how to handle it, put it into the S class. It is easier to switch the location of an S-class attribute than to find attributes to be extracted from their classes.


