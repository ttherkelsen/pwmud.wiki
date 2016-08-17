A configuration object follows this EBNF:

In short:
* The file is read line by line
* Space is the the only valid whitespace character, and it is always optional to use whitespace
* All characters following a '#' character on a line are ignored, including the '#'
* Empty lines are ignored, unless they are part of a string definition