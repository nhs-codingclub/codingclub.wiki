###Using Python as a calculator:

<pre>&gt;&gt;&gt; 4 + 7
&gt;&gt;&gt; 4 - 7
&gt;&gt;&gt; 4 / 7
&gt;&gt;&gt; 4 * 7
&gt;&gt;&gt; 4 ** 7</pre>

You can get more math functions:
<pre>from math import *
sqrt(16)
cos(pi)</pre>

Whole-number division:
<pre>16 // 5</pre>

Remainder (also called modulus):
<pre>16 % 5</pre>

Order of operations is followed:
<pre>2 + 4 * 7
2 + (4 * 7)
(2 + 4) * 7</pre>

You can define variables:
<pre>x = 4 * 7
x
x + 2</pre>

Variables can be more than one letter (and should be descriptive names):
<pre>myVariable = 100 * 3 / 4</pre>

<code>camelCase</code> and <code>snake_case</code> are two different conventions for separating words in variable names, since you can't use spaces.

You can change variables:
<pre>x = 5
x
x = 4
x
x = x + 1
x
x = x + 1
x
x = x * 2
x</pre>

Shorthand for changing variables:
<pre>x += 1
x
x -= 1
x
x *= 2
x
x /= 5
x</pre>

Wherever you use a variable, you can substitute in instead. For example, instead of doing
<pre>a = 5 * 8
b = a / 9</pre>
You could do 
<pre>b = (5 * 8) / 9</pre>
Variables are useful because they allow you to use a value more than once without recalculating it. Variables also make the code easier to understand if their names are descriptive.

###Using strings:

Strings are text.

<pre>myString = "hello world"
myString
myString[0]
myString[1]
myString[0:2]
myString[:2]
myString[6:11]
myString[6:]</pre>

Remember, things can be substituted in. For example, you could replace
<pre>myString = "hello world"
myString[6:]</pre>
with
<pre>"hello world"[6:]</pre>

###Booleans (true or false):

Boolean values are either true or false.

<pre>a = 5
b = 6</pre>
Use the <code>==</code> operator to ask "are these equal." This is different from <code>=</code> which means "make the variable on the left equal to the thing on the right."
<pre>a == 5
a == 6
b == 6</pre>
You can use less than, greater than, less than or equal to, and greater than or equal to signs:
<pre>a &lt; 4
a &gt; 4
a &gt;= 4
a &lt;= 4</pre>
You can use <code>and</code>, <code>or</code>, and <code>not</code> with boolean values:
<pre>a == 5 or a == 6
a == 6 or a == 7
a &lt; 6 or a &gt; 8
a == 5 and b == 6
a == 5 and b == 4
a &gt; 3 and a &lt; 10
not a == 6
not (a == 5 and b == 6)</pre>

Since the pieces like <code>a == 5</code> in the examples above evaluate to either <code>True</code> or <code>False</code>, we could replace them with just plain <code>True</code> or <code>False</code>:
<pre>True or True
True or False
False or False
True and True
True and False
False and False
not True
not False</pre>
This isn't useful for much except testing out <code>and</code>, <code>or</code>, and <code>not</code>.

###Lists:

<pre>myList = [5,4,3]
myList
myList[0]
myList[1]
myList[2]
myList[3]
myList[0] = 10
myList
myList.append(19)
myList</pre>

###Dictionaries:

Dictionaries are used to associate things with other things. Think of a real-life dictionary for example: each word is associated with a definition.

In this example, a Python dictionary is used to store information about a person:
<pre>somePerson = {"name": "Fred", "age": 27}
somePerson</pre>
You can look up each piece of information:
<pre>somePerson["name"]
somePerson["age"]</pre>
You can change the information:
<pre>somePerson["age"] += 1
somePerson</pre>
You can add information:
<pre>somePerson["favorite foods"] = "pizza"
somePerson</pre>