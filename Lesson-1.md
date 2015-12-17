###Using Python as a calculator:

<pre>&gt;&gt;&gt; 4 + 7
&gt;&gt;&gt; 4 - 7
&gt;&gt;&gt; 4 / 7
&gt;&gt;&gt; 4 * 7
&gt;&gt;&gt; 4 ** 7</pre>

You can get more math functions:
<pre>&gt;&gt;&gt; from math import *
&gt;&gt;&gt; sqrt(16)
&gt;&gt;&gt; cos(pi)</pre>

Whole-number division:
<pre>&gt;&gt;&gt; 16 // 5</pre>

Remainder (also called modulus):
<pre>&gt;&gt;&gt; 16 % 5</pre>

Order of operations is followed:
<pre>&gt;&gt;&gt; 2 + 4 * 7
&gt;&gt;&gt; 2 + (4 * 7)
&gt;&gt;&gt; (2 + 4) * 7</pre>

You can define variables:
<pre>&gt;&gt;&gt; x = 4 * 7
&gt;&gt;&gt; x
&gt;&gt;&gt; x + 2</pre>

Variables can be more than one letter (and should be descriptive names):
<pre>&gt;&gt;&gt; myVariable = 100 * 3 / 4</pre>

<code>camelCase</code> and <code>snake_case</code> are two different conventions for separating words in variable names, since you can't use spaces.

You can change variables:
<pre>&gt;&gt;&gt; x = 5
&gt;&gt;&gt; x
&gt;&gt;&gt; x = 4
&gt;&gt;&gt; x
&gt;&gt;&gt; x = x + 1
&gt;&gt;&gt; x
&gt;&gt;&gt; x = x + 1
&gt;&gt;&gt; x
&gt;&gt;&gt; x = x * 2
&gt;&gt;&gt; x</pre>

Shorthand for changing variables:
<pre>&gt;&gt;&gt; x += 1
&gt;&gt;&gt; x
&gt;&gt;&gt; x -= 1
&gt;&gt;&gt; x
&gt;&gt;&gt; x *= 2
&gt;&gt;&gt; x
&gt;&gt;&gt; x /= 5
&gt;&gt;&gt; x</pre>

Wherever you use a variable, you can substitute in instead. For example, instead of doing
<pre>&gt;&gt;&gt; a = 5 * 8
&gt;&gt;&gt; b = a / 9</pre>
You could do 
<pre>&gt;&gt;&gt; b = (5 * 8) / 9</pre>
Variables are useful because they allow you to use a value more than once without recalculating it. Variables also make the code easier to understand if their names are descriptive.

###Using strings:

Strings are text.

<pre>&gt;&gt;&gt; myString = "hello world"
&gt;&gt;&gt; myString
&gt;&gt;&gt; myString[0]
&gt;&gt;&gt; myString[1]
&gt;&gt;&gt; myString[0:2]
&gt;&gt;&gt; myString[:2]
&gt;&gt;&gt; myString[6:11]
&gt;&gt;&gt; myString[6:]</pre>

Remember, things can be substituted in. For example, you could replace
<pre>&gt;&gt;&gt; myString = "hello world"
&gt;&gt;&gt; myString[6:]</pre>
with
<pre>&gt;&gt;&gt; "hello world"[6:]</pre>

###Booleans (true or false):

Boolean values are either true or false.

<pre>&gt;&gt;&gt; a = 5
&gt;&gt;&gt; b = 6</pre>
Use the <code>==</code> operator to ask "are these equal." This is different from <code>=</code> which means "make the variable on the left equal to the thing on the right."
<pre>&gt;&gt;&gt; a == 5
&gt;&gt;&gt; a == 6
&gt;&gt;&gt; b == 6</pre>
You can use less than, greater than, less than or equal to, and greater than or equal to signs:
<pre>&gt;&gt;&gt; a &lt; 4
&gt;&gt;&gt; a &gt; 4
&gt;&gt;&gt; a &gt;= 4
&gt;&gt;&gt; a &lt;= 4</pre>
You can use <code>and</code>, <code>or</code>, and <code>not</code> with boolean values:
<pre>&gt;&gt;&gt; a == 5 or a == 6
&gt;&gt;&gt; a == 6 or a == 7
&gt;&gt;&gt; a &lt; 6 or a &gt; 8
&gt;&gt;&gt; a == 5 and b == 6
&gt;&gt;&gt; a == 5 and b == 4
&gt;&gt;&gt; a &gt; 3 and a &lt; 10
&gt;&gt;&gt; not a == 6
&gt;&gt;&gt; not (a == 5 and b == 6)</pre>

Since the pieces like <code>a == 5</code> in the examples above evaluate to either <code>True</code> or <code>False</code>, we could replace them with just plain <code>True</code> or <code>False</code>:
<pre>&gt;&gt;&gt; True or True
&gt;&gt;&gt; True or False
&gt;&gt;&gt; False or False
&gt;&gt;&gt; True and True
&gt;&gt;&gt; True and False
&gt;&gt;&gt; False and False
&gt;&gt;&gt; not True
&gt;&gt;&gt; not False</pre>
This isn't useful for much except testing out <code>and</code>, <code>or</code>, and <code>not</code>.

###Lists:

<pre>&gt;&gt;&gt; myList = [5,4,3]
&gt;&gt;&gt; myList
&gt;&gt;&gt; myList[0]
&gt;&gt;&gt; myList[1]
&gt;&gt;&gt; myList[2]
&gt;&gt;&gt; myList[3]
&gt;&gt;&gt; myList[0] = 10
&gt;&gt;&gt; myList
&gt;&gt;&gt; myList.append(19)
&gt;&gt;&gt; myList</pre>

###Dictionaries:

Dictionaries are used to associate things with other things. Think of a real-life dictionary for example: each word is associated with a definition.

In this example, a Python dictionary is used to store information about a person:
<pre>&gt;&gt;&gt; somePerson = {"name": "Fred", "age": 27}
&gt;&gt;&gt; somePerson</pre>
You can look up each piece of information:
<pre>&gt;&gt;&gt; somePerson["name"]
&gt;&gt;&gt; somePerson["age"]</pre>
You can change the information:
<pre>&gt;&gt;&gt; somePerson["age"] += 1
&gt;&gt;&gt; somePerson</pre>
You can add information:
<pre>&gt;&gt;&gt; somePerson["favorite foods"] = "pizza"
&gt;&gt;&gt; somePerson</pre>