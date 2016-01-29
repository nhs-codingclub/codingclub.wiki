Download graphics.py from [here](http://mcsp.wartburg.edu/zelle/python/graphics.py). Find the folder where python is installed on your computer and put the graphics.py file in the `Lib` folder.

This file gives python the ability to draw graphics on the screen. Let's test it out from IDLE. First create a window and make the variable `win` refer to the window:

<pre>&gt;&gt;&gt; from graphics import *
&gt;&gt;&gt; win = GraphWin('Title',600,600)</pre>

Next let's create a point and make the variable `myPoint` refer to the point. The numbers are the coordinates of the point (from the top left corner of the window).

<pre>&gt;&gt;&gt; myPoint = Point(100,100)</pre>

Now draw the point in the window:

<pre>&gt;&gt;&gt; myPoint.draw(win)</pre>

The `.draw()` used here is called a "method," meaning it's a thing the point can do. it's similar to a function.

You can also create a point and draw it all in one line of code:

<pre>&gt;&gt;&gt; Point(50,50).draw(win)</pre>

Since `myPoint` is equal to `Point(100,100)`, you can substitute in `Point(100,100)` in place of `myPoint`. This is just like how you can replace any variable with it's value in math.

You can try drawing a circle:

<pre>&gt;&gt;&gt; Circle(Point(100,100),50).draw(win)</pre>

We could also draw a circle like this:

<pre>&gt;&gt;&gt; myPoint = Point(100,100)
&gt;&gt;&gt; myCircle = Circle(myPoint,50)
&gt;&gt;&gt; myCircle.draw(win)</pre>

This does the exact same thing. It's just split up into 3 steps.

The following code will draw circles whenever you click on the window:

<pre>&gt;&gt;&gt; while(True):
        Circle(win.getMouse(),50).draw(win)</pre>

There are more things you can do with graphics.py. [Here's](http://mcsp.wartburg.edu/zelle/python/graphics/graphics/index.html) a list of things you can do and [here's](http://anh.cs.luc.edu/python/hands-on/3.1/handsonHtml/graphics.html) a great tutorial.