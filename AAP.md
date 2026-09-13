
<section>
<h1>Algorithmic & Programming Unit</h1>
<p>All notes are self written in an attempt to quickly write down what I know about the class. Click <a href="courseOverview.md">here</a> to go back to the table of contents.</p>

</section>


Language: python

For loop: fixed number of times to repeatedly run

While loop: unknown number of times to repeatedly run based on a certain set of condition(s)

Street: horizontal
Avenue: vertical

Indentation: to organize code in a way that is recognizable by the compiler and to recognize embedded functions or statements

def to define function

```
def functionName():
call a function with functionName()
```


<h2>Examples of each of these</h2>
```python

for i in range(5):
    move()
    """ moves 5 times """

while front_clear() and number_steps == 3:
    turn_right()
    move()
    """ turns right and moves until the front is not clear and the number of moves is not equal to 3. """

def move_straight():
    move()
    move()
    """ moves twice """
```
