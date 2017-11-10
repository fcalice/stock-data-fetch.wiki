Here's a simple introduction to how the cyclomatic complexity in computed => [Introduction to Code Metrics](http://radon.readthedocs.io/en/latest/intro.html)

To keep cyclomatic complexity low is important for other developers to understand and maintain your code. Generally we try to write short functions with single responsibility to avoid high CC. When you have a function too complicated, you can consider if it fits in the following scenarios.


## Homogeneous `if ... elif ... else`

As there's no `switch ... case ...` in Python as in other language, you may want to use a lot of `if` to handle similar case. This can make the code heavy. Here is an example of such code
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
A clean way for this situation is to create a mapping dictionary. In Python functions are also object. Like this
```Python
action_map = {"a": action_a, "b": action_b, "c": action_c}
action = action_map.get(value, action_default)
action()
```
Of course, when the action of each case if more complex, you should consider polymorphism to refactor it to subclasses.

## Inhomogeneous conditional logic and loop

This is really bad. It is better to refactor the code with [single responsibility principle](http://www.oodesign.com/single-responsibility-principle.html). Be nice and consider other people who will read and add new features on such code later. Take the following piece of code as an example

```Python
if value_a == "a":
   action_a()
   if value_b ! = "c":
      action_a()
elif value_b == "b" and value_c == "d":
    action_b()
elif value_c != "c":
    action_c()
```

Imagine one day you are asked to add a feature on it. It's hard to figure out which case will land on where. Will you feel a pleasure to work with it ?