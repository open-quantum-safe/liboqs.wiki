Implementation characteristics

* Implementations must clear (zero-out) memory involving secrets prior to termination.  _(Need to indicate which OQS helper function does that.)_
* Memory access patterns and runtime should be independent of secret data (i.e., "constant time").
* Public APIs must be documented using Doxygen.

Coding conventions

* There is a prettyprint script as part of the Makefile that uses clang-format to check for formatting inconsistencies.  Note that this script provides necessary (but not sufficient) formatting checks.
* Tabs are used for indentation.
* Lines can be arbitrarily long and are not limited to 80 characters.
* Braces for function definitions, if statements, and for loops open on the same line as the function definition/if statement/for loop.
* Our goal is to work towards the Misra C guidelines.