walking is the default form of movement in scrabdackle. it is accessible from the very start of the game.

___

## speed

the max speed cap for walking is 160, or ~2.67 pixels every second, and blue accelerates by 50 speed every frame.

x and y speed values depend on what keys are pressed (still figuring the exact logistics out), but the magnitude is always equal to the speed mentioned above.

___

## optimal angles

by alternating between inputs, blue can move at a more optimal angle over cardinal and ordinal directions.

(ex: alternate between w,d for 2 frames and w for 1 frame instead of two long w.d and w inputs)

___

## fast turns

the most basic way to turn 90 degrees is to switch from one key to another (ex: w -> d). however, this gives you the biggest arc in your turn.

it is much more optimal to switch between three directions accordingly (in this case: w -> s,d for 5f -> d). this will give you a much sharper turn, which can be very rewarding when rounding another corner.

*the best way to turn 90 degrees* in this case is (w -> d for 1f -> s,d for 4f -> d). this will give you a slightly bigger arc, but gains 1 pixel of horizontal distance over the other two, making it best for general cases.