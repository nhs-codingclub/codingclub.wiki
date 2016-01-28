Download graphics.py from [here](http://mcsp.wartburg.edu/zelle/python/graphics.py). Find the folder where python is installed on your computer and put the graphics.py file in the `Lib` folder.

<pre>&gt;&gt;&gt; from graphics import *
&gt;&gt;&gt; win = GraphWin('Title',600,600)</pre>

Here you're creating a window making the variable `win` refer to the window

<pre>&gt;&gt;&gt; myPoint = Point(100,100)</pre>

Here you're creating a point making the variable `myPoint` refer to the point. The numbers are the coordinates of the point.

<pre>&gt;&gt;&gt; myPoint.draw(win)</pre>

The `.draw()` used above is called a "method," meaning it's a thing the point can do. it's similar to a function.

<pre>&gt;&gt;&gt; Point(50,50).draw(win)</pre>

This is an example of how you can do things with fewer lines of code. Since `myPoint` is equal to `Point(100,100)`, you can substitute in `Point(100,100)` in place of `myPoint`. This is just like how you can replace a variable with it's value in math.

<pre>&gt;&gt;&gt; Circle(Point(100,100),50).draw(win)
&gt;&gt;&gt; while(True):
	Circle(win.getMouse(),50).draw(win)</pre>