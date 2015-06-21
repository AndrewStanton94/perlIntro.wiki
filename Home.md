Welcome to the perlIntro wiki!
Here I will document what I have used and learnt in perl.

#Variables and context
Places to store data. The preceding symbols are context, not just part of the name.
##Scalar $
For a single piece of data.

Array variable in scalar context returns the size of the collection.
Indexed array returns the scalar. Index with []

##Array @
Collection of data.
Data in (), comma separated values or use qw to convert a collection of barewords into csv quotes.

##Hash %
Key-value pairs.
An array in hash context will make a hash.
`my %hash = ('key', 'value', 'key1', 'value1');`
`my %hash = ('key' => 'value', 'key1' => 'value1');`

##Function &
`fx() == &fx`

#Flow control
if 
unless

while until

for

foreach
`foreach(@list){}` uses $_ as stepper variable.
`foreach my $var (@list){}` uses $var as stepper variable.

#Functions
## Output
These take a list and send it to STDOUT unless told otherwise
* print
* say (use 5.010;)

###printf
Like C: 'format string', (list, of, args);
####Datatypes
* %s String
* %f Float, fixed
* %e || %E Float exponent
* %g As %e or %f
* %d || %i signed int
* %u unsigned int

####Formating
* \+ prefix non-negative number with a plus sign
* \- left-justify within the field
* 0 use zeros, not spaces, to right-justify
* int minimum width
* .number precision / max width

####Parameter indexing
To use a particular variable `index$` between % and data type.
Without this, leftmost unused variable chosen.
<http://perldoc.perl.org/functions/sprintf.html>

## String
*chomp -> Removes character denoting end of input. Edits in-place.
*split match string -> String to array splitting on match (if match = '' it will split each character)
*substring string, offset, length, replacement
*uc -> to uppercase
*lc -> to lowercase
*ord -> ordinal value of char[0]. A=65. From ASCII

## Array
*join

## File IO
* open variableName, 'modifier&filename'
###Modifier
* < for read
* > write
* >> append

close variableName

#Modules & Use
##strict
###variables
Enforces use of `my` to avoid scope issues
###reference
See <http://www.perlmonks.org/?node=use%20strict%20warnings%20and%20diagnostics%20or%20die>
Prevents abuse of references (ptrs)
###sub
By default any bareword is treated as a function. Not safe.

##warnings
* Single use of a variable (typo)

#Sub

#OO