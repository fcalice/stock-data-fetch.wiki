Here's a short introduction about how the cyclomatic complexity (CC) in computed: [Introduction to Code Metrics](http://radon.readthedocs.io/en/latest/intro.html)

Keeping low CC is important for other developers to understand and maintain your code. Generally, we try to write short functions with single responsibility to avoid high CC. The following scenarios describe functions with high CC and the ways to decrease the complexity.


## Homogeneous `if ... elif ... else`

As there's no `switch ... case ...` in Python as in other languages, you might want to implement similar code by using many `if ... else ...` statements. This can make the code heavy. Here is an example
```Python
if value == "a":
    action_a()
elif value == "b":
    action_b()
elif value == "c":
    action_c()
else:
    action_default()
```
A clean way for this situation is to create a mapping dictionary. In Python, functions are also object. So the code above can be written as this
```Python
action_map = {"a": action_a, "b": action_b, "c": action_c}
action = action_map.get(value, action_default)
action()
```
Of course, when the *action* of each case is more complex, you should consider polymorphism to refactor it into class.

## Inhomogeneous conditional logic and loop

Consider the following piece of code
```Python
if value_a == "a":
   action_a()
   if value_b != "c":
      action_a()
if value_b == "b" and value_c == "d":
    action_b()
if value_c != "c":
    action_c()
```
This is really bad. The work flow is hard to follow. It is difficult to figure out which case will land where. You'd better refactor the code with [single responsibility principle](http://www.oodesign.com/single-responsibility-principle.html). Be nice and thoughtful to people who will read and maintain your code later. 

Imagine one day you are asked to add a feature to this code. Will you enjoy working on it ?

---
You can find more details about this subject in this [post](https://fcalice.github.io/technical/Python-Cyclomatic-Complexity/).