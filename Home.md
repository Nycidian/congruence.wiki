#Congruence

In a geometric sense congruence(≅) means that two shapes have the same size and shape or each has the same size and shape as the others reflection. By using Rigid Motions; translation, rotations, and reflection or any combination of the aforementioned, if two shapes can overlay each other in all regards, they are congruent shapes.
![Congruent Triangles](http://i.imgur.com/e5DYSkx.png)


When dealing with lists or other ordered iterables one could also look at their congruence. One option is to treat the iterables as if they were line segments, a geometric shape with a distinct start and end point this is trivial using equality and `reversed()`. 

![Flat Iterables](http://i.imgur.com/FBkuon0.png)

There is another way of looking at iterables, like a polygon. If viewed as a polygon then the iterable has not definitive start or end. The iterables order then can be rotated by moving either end to the other end, this maintains the relative order between each item but not the overall order.

![Cyclic Iterables](http://i.imgur.com/pJb7pQX.png)

###Shape

Shape in geometry has to deal with how relate to themselves. The shape of a circle is seen by its diameter which is the measure between it's center and edge. the shape of a polygon is seen by the length of each side and the angle between them. So in a computational sense the shape of a ordered list would be seen by looking at each object in a list and their relation to each other.

###Size

Size would equate to the length of the iterable. 

###Translation

Translation is simply taking an object and moving each part of it equally in a direction. In a computational sense an ordered iterable could be considered to move between containers. 

###Reflection

Reflection is perhaps the easiest to seen an analogy for as a ordered iterable is essentially a line and a reflection of a line is simply reversing the order of the points.

###Rotation

For rotation if [modular arithmetic](http://en.wikipedia.org/wiki/Modular_arithmetic) is used to access the ordered iterable then that iterable can effectively rotate.
 

Keeping the above in mind, the following is true.

`list('a', 'b', 'c', 'd') ≅ list('a', 'b', 'c', 'd')`

The above should be blatantly obvious as two equal objects are congruent. However, the next comparison would also be true and not blatantly self-evident.

`tuple('b', 'a', 'd', 'c') ≅ list('b', 'c', 'd', 'a')`

By using what has been defined above it is possible to show they are congruent.

Translation: Use `tuple()` on the second iterable.

`tuple('b', 'a', 'd', 'c') ≅ tuple('b', 'c', 'd', 'a')`

Reflection: Use `reversed()` on the second iterable.

`tuple('b', 'a', 'd', 'c') ≅ tuple('a', 'd', 'c', 'b')`

_At this point you likely can see the two lists are congruent._

Rotation: `pop()` the first 3 items on the second iterable and place them in order on the back.

`tuple('b', 'a', 'd', 'c') ≅ tuple('b', 'a', 'd', 'c')`


The downfall of this method is one has to know the exact steps to take in to get this which is trivial in the case of translation and reflection but could become monumentally non-trivial in the case of rotation. There is a better solution, a method to check an iterables shape and length independent of its translation, reflection or rotation. 


##Relational Shape

To see the shape and length of a iterable you can build an iterable of ordered iterables, a 'Relational Shape.' 

Each position will have a list starting with themselves and in order add each further object to their list wrapping around adding those before it to the end. For example with the following.

`list('a', 'b', 'c', 'd')` 

The relational value would look like thus. 

`['abcd', 'bcda', 'cdab', 'dabc']` 

As can be seen each value in the relational shape contains the entire iterable with its relational order intact but rotated to place it's value first. This process also puts the length, and reflection as inherent information to each sub iterable within the relational shape. Rotation is also inherent due to each sub iterables order. As rotation does not matter for congruence we no longer need the outer list to be ordered this allows the use of an unordered iterable making it simple to compare two relational shapes regardless of the rotation.

`set(['abcd', 'bcda', 'cdab', 'dabc'])` 

One last issue is that the reflection is still buried within each position. To deal with this instead of one iterable per object two must be created, in the above list the following would be created for the an object.

` 'a' -> 'abcd', 'adcb'`

Giving the following set.

`set(['abcd', 'adcb', 'bcda', 'badc', 'cdab', 'cbad', 'dabc', 'dcba'])` 


##Optimization

The above implementation works but with larger iterables grows exponentially at somewhere near a 2n^2 rate. This can be improved greatly. The most important thing to note is each object within the relational shape contains all the information for the original iteration as far as shape and length. Given this all that needs to be compared are two positions, the problem being that they must be the same position adjusted for any rigid motions. This is simpler than it might seem as we also know that if two iterables are congruent they contain the same objects meaning if we pick any unique object in that iterable in a repeatable manner then if we do the same in another iterable given they are congruent they will be the same object. If we iterate through the iterable and find the object that has the lowest occurrence and then iterate only through those values and create a frozenset for each value like thus.

` frozenset(tuple(iterable[n], iterable[n+1]), tuple(iterable[n], iterable[n-1]))`

We can then find the lowest occurrence in those tuples and repeat adding another place to each inner tuple. Eventually this process will yield unique objects, given multiple unique objects, hash each and use the one with max value. While much more complicated to code this process will in almost all cases be linear instead of exponential.

#Congruent Hash

Once you have a unique position you then can build a Congruent Hash. This is a hash of a frozenset containing two immutable iterables created from your original iterable. 

Given `list('a', 'b', 'c', 'd')` the max hash would be 'd' giving this for a congruent hash.

`hash(('Congruent Hash', frozenset('dabc', 'dcba')))`