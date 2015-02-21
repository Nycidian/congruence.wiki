##_initialization_
######Congruence(alpha_iterable=None, reflect=True, cyclic=True) 


* alpha_iterable: This must be a ordered non-mutable iterable (tuple, string, etc.) or None
* reflect: Boolean
* cyclic: Boolean
  
##_Callable_
######_\<instance\>_(beta_iterable=None, omega_iterable=None) 


* beta_iterable: any ordered iterable or None
* omega_iterable: any ordered iterable or None

Depending on the value of the stored alpha_iterable and the values of beta_iterable and omega_iterable this callable will function in various manners. The following table shows the results in order of precedence.

alpha_iterable | beta_iterable| omega_iterable | Action
:---: | :---: | :---: | ---:
_any_ |None|_any_|None → alpha_iterable
None |ordered iterable|ordered iterable| beta_iterable ≅ omega_iterable
None |ordered non-mutable iterable|None| beta_iterable → alpha_iterable
None |ordered mutable iterable|None| Raises TypeError 
ordered non-mutable iterable |ordered iterable|None| alpha_iterable ≅ beta_iterable
ordered non-mutable iterable |ordered iterable|ordered iterable| alpha_iterable ≅ beta_iterable ≅ omega_iterable


##_Instance Variables_

######_\<instance\>_.alpha_iterable
Contains a stored ordered non-mutable iterable

######_\<instance\>_.reflect
Boolean that determines whether reversed iterables will also be compared for congruence.

######_\<instance\>_.cyclic
Boolean that determines whether the  iterables will be compared as linear or cyclic.

######_\<instance\>_.congruence_set
A frozenset that contains a string and one or two iterables. The string denotes the congruence type. The iterables are derived form the alpha iterable and whether the instance is cyclic/reflected. Two instances of two congruent iterables will have identical congruence sets.


##_Hashing_
######_hash(\<instance\>_)