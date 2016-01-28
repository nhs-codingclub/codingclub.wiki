where we're going (show them graphics.py game example)

you can import stuff
>>> from math import sin, pi
>>> sin(pi/2)
mention function call syntax
>>> from math import *
>>> cos(0)
>>> floor(1.3)

press alt+p repeatedly to get recent commands

graphics.py from REPL
>>> from graphics import *
>>> win = GraphWin('Title',600,600)
explain you're creating a window making the variable `win` the window
>>> myPoint = Point(100,100)
explain you're creating a point making the variable `win` the point
>>> myPoint.draw(win)
explain that the `.draw()` is method, meaning it's a thing the point can do. it's similar to a function.
explain coordinates
>>> Point(50,50).draw(win)
this is simply substitution
>>> Circle(Point(100,100),50).draw(win)
>>> while(True):
	Circle(win.getMouse(),50).draw(win)

------------------------------------------------------

io
type conversions str(), int(), float()
can you make a quadratic formula program?

------------------------------------------------------
break for quadratic formula program or messing with graphics.py (show them the tutorial)
------------------------------------------------------

while
  print numbers 1-100
for
  print numbers 1-100
interactive graphics.py circles in loop

------------------------------------------------------

look at code of graphics.py game example

------------------------------------------------------
------------------------------------------------------

if
functions
