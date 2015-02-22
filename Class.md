##_initialization_
######Congruence(alpha_sequence=None, reflect=True, cyclic=False) 


* alpha_sequence: This must be a immutable sequence (tuple, string, etc.) or None
* reflect: Boolean
* cyclic: Boolean

_The alpha_sequence does not accept a mutable sequence due to it being a storage of not only the sequence but the congruence set of that sequence.  The congruence set requires a immutable sequence. If you must compare mutable sequences you can initialize an empty instance and then call the instance with only the beta and omega sequences which allows two mutable sequence to be compared for congruence._
  
##_Callable_
######_\<instance\>_(beta_sequence=None, omega_sequence=None) 


* beta_sequence: any ordered sequence or None
* omega_sequence: any ordered sequence or None

Depending on the value of the stored alpha_sequence and the values of beta_sequence and omega_sequence this callable will function in various manners. The following table shows the results in order of precedence.

alpha_sequence | beta_sequence| omega_sequence | Action
:---: | :---: | :---: | ---:
_any_ |None|_any_|None → alpha_sequence
None |sequence|sequence| beta_sequence ≅ omega_sequence
None |immutable sequence|None| beta_sequence → alpha_sequence
None |mutable sequence|None| Raises TypeError 
immutable sequence |sequence|None| alpha_sequence ≅ beta_sequence
immutable sequence |sequence|sequence| alpha_sequence ≅ beta_sequence ≅ omega_sequence


##_Instance Variables_

######_\<instance\>_.alpha_sequence
A stored immutable sequence

######_\<instance\>_.reflect
Boolean that determines whether reversed sequence will also be compared for congruence. Should not be set directly use _\<instance\>_.set_reflect().

######_\<instance\>_.cyclic
Boolean that determines whether the sequence will be compared as linear or cyclic. Should not be set directly, use _\<instance\>_.set_cyclic().

######_\<instance\>_.congruence_set
A frozenset that contains a string and one/two sequences. The string denotes the congruence type. The sequences are derived from the alpha sequence and whether the instance is cyclic/reflected. Two instances made from two congruent sequences will have identical congruence sets. This should not be set directly.

##_Instance Methods_

######_\<instance\>_.reset(alpha_sequence=None, reflect=True, cyclic=False)
Effectively reinitialized the instance of Congruence.

######_\<instance\>_.set_reflect(reflect=False)
Sets the reflect Boolean. Defaults to the opposite of the initialization default.

######_\<instance\>_.set_cyclic(cyclic=True)
Sets the cyclic Boolean. Defaults to the opposite of the initialization default.

######_\<instance\>_.make_congruence_set(sequence, cyclic=None, reflect=None)
Returns a frozenset that should only be shared between congruent ordered sequences modified by the Boolean values of reflect and cyclic. If either cyclic or reflect are not set (default to None) then this method will use the value of the variables of the instance object.


##_Dunder Methods_
######hash(_\<instance\>_)
Will return a hash of the current _\<instance\>_.congruence_set

######_\<instance\>_ == _\<object\>_
compares the hash of the _\<instance\>_ to the hash of the _\<object\>_ returns true if they are equal, false otherwise