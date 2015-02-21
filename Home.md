#Congruence

In a geometric sense congruence(≅) means that two shapes have the same size and shape or each has the same size and shape as the others reflection. By using Rigid Motions; translation, rotations, and reflection or any combination of the aforementioned, if two shapes can overlay each other in all regards, they are congruent shapes.
![Congruent Triangles](http://i.imgur.com/e5DYSkx.png)


When dealing with lists or other ordered iterables one could also look at their congruence. 

One option is to treat the iterables in a linear fashion like a line with a distinct start and end point. 

![Flat Iterables](http://i.imgur.com/FBkuon0.png)

There is another way of looking at iterables in cyclic fashion like a polygon. If viewed as a polygon then the iterable has no definitive start or end. The iterables order then can be rotated by moving either end to the other end, this maintains the relative order between each item but not the overall order.

![Cyclic Iterables](http://i.imgur.com/pJb7pQX.png)

This module allows iterables to be compared for congruence in either a linear or a cyclic fashion, by default it also includes reflection comparison but this can be turned off.