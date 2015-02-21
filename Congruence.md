##_initialization_
######Congruence(alpha_iterable=None, reflect=True, cyclic=False) 


* alpha_iterable: This must be a ordered immutable iterable (tuple, string, etc.) or None
* reflect: Boolean
* cyclic: Boolean

_The alpha_iterable does not accept a mutable ordered iterable due to it being a storage of not only the iterable but the congruence set of that iterable.  The congruence set requires an immutable iterable. If you must compare mutable ordered iterables you can initialize an empty instance and then call the instance with only the beta and omega iterables which allows two mutable iterables to be compared for congruence._
  
##_Callable_
######_\<instance\>_(beta_iterable=None, omega_iterable=None) 


* beta_iterable: any ordered iterable or None
* omega_iterable: any ordered iterable or None

Depending on the value of the stored alpha_iterable and the values of beta_iterable and omega_iterable this callable will function in various manners. The following table shows the results in order of precedence.

alpha_iterable | beta_iterable| omega_iterable | Action
:---: | :---: | :---: | ---:
_any_ |None|_any_|None → alpha_iterable
None |ordered iterable|ordered iterable| beta_iterable ≅ omega_iterable
None |ordered immutable iterable|None| beta_iterable → alpha_iterable
None |ordered mutable iterable|None| Raises TypeError 
ordered immutable iterable |ordered iterable|None| alpha_iterable ≅ beta_iterable
ordered immutable iterable |ordered iterable|ordered iterable| alpha_iterable ≅ beta_iterable ≅ omega_iterable


##_Instance Variables_

######_\<instance\>_.alpha_iterable
A stored ordered immutable iterable

######_\<instance\>_.reflect
Boolean that determines whether reversed iterables will also be compared for congruence. Should not be set directly use _\<instance\>_.set_reflect().

######_\<instance\>_.cyclic
Boolean that determines whether the  iterables will be compared as linear or cyclic. Should not be set directly use _\<instance\>_.set_cyclic().

######_\<instance\>_.congruence_set
A frozenset that contains a string and one/two iterables. The string denotes the congruence type. The iterables are derived form the alpha iterable and whether the instance is cyclic/reflected. Two instances of two congruent iterables will have identical congruence sets. This should not be set directly.

##_Instance Methods_

######_\<instance\>_.reset(alpha_iterable=None, reflect=True, cyclic=False)
Effectively reinitialized the instance of Congruence.

######_\<instance\>_.set_reflect(reflect=False)
Sets the reflect Boolean. Defaults to the opposite of the initialization default.

######_\<instance\>_.set_cyclic(cyclic=True)
Sets the cyclic Boolean. Defaults to the opposite of the initialization default.

######_\<instance\>_.make_congruence_set(iterable, cyclic=None, reflect=None)
Returns a frozenset that should only be shared between congruent ordered iterables modified by the Boolean values of reflect and cyclic. If either cyclic or reflect are not set (default to None) then this method will use the value of the variables of the instance object.


##_Dunder Methods_
######hash(_\<instance\>_)
Will return a hash of the current _\<instance\>_.congruence_set

######_\<instance\>_ == _\<object\>_
compares the hash of the _\<instance\>_ to the hash of the _\<object\>_ returns true if they are equal, false otherwise