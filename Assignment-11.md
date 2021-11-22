We’ll use our skills to create a clock class that can keeptrack of hours, minutes and seconds.   The you should be able to create an instance with values for hour, minutes and seconds.  You’ll want to make a new class with a __ini__ method.  You’ll want to set the attributes for hour, minute, and second in the init.
[ss](https://1drv.ms/u/s!AliB3lTCgkilg4x32Ckgayc3mi5OIA?e=7gpWFF)
[ss2](https://1drv.ms/u/s!AliB3lTCgkilg4x2LxW4rYA86X0UcQ?e=bagJ6u)
[ss3](https://1drv.ms/u/s!AliB3lTCgkilg4x4P689w_-OGGyi-g?e=aAFCte)
[workbook](https://1drv.ms/u/s!AliB3lTCgkilg4x5-fSQtWNezcl7dA?e=MbdAQt)
Import time
Class set up for clock
Init function creating default self values to 0
set perimeters for max and min values(0-60)with if/elif/else statements
Tick function increments the second by one. If the minutes and hours would be affected by the increase, they are changed as well with nested if statements.
String function sets the outputted hour, minute, and second and calls the clock type function.
Clock type function gets the user's input for what type of clock it is. Sets the hour perimeters. Formats the way the output should be displayed.
Main gets the input from user for the current data. While loop prints the clock, increments, and sleeps for 1.
[Source Code](https://github.com/Alifielder/CS101Lab/blob/main/Assignment%2311/clock.py)