This document describes how output parsing works in the corelib.

Any object that wish to parse output (even if it is not interactive,
that is, network connected to a client), must extend the output
mixin.

The goal of parsing output is to make things like changing text
colour, text wrapping, and more advanced features like tables or
lists, independant of screen width as well as easy to use by code in
the library.

The format used is SGML-like, which means a typical text string might
look something like this:

    Some text in the default colour, <red>some text in red</red>, some
    more text in the default colour.

The following rules apply to the text parsing:

  * White space characters are: "\n", "\t" and " ".

  * Any character with ascii value < 32, which is not a white space
    character, is illegal and will cause parsing to fail.

  * As white space is used to separate text tokens (ie., words),
    multiple white space in sequence has no special meaning.

  * Text wrapping can only occur between two text tokens.  This string
    would be seen as one text token, and thus would be wrapped as one
    "word":

        abc<white>def</white>ghi

    While this string would be seen as three text tokens, and thus
    could be wrapped between any of them:

        abc <white>def</white> ghi

  * If a text token is longer than the width of the screen, it will be
    wrapped to match the width of the screen.

  * One space character is inserted between text tokens, with two exceptions:

      * Two spaces characters are inserted after a token, if it ends
        with "."

      * No space characters are inserted after the last token on a
        line.

  * Command start tokens are defined as "<" command ">", for example
    `"<white>"`.  The effect of the command is applied until the
    corresponding end token is seen.  End tokens are defined as "</"
    command ">", for example `"</white>"`.  A token can be started and
    ended in the same token by ending it with "/", for example `"<br/>"`.

  * To output a "<" character, use the entity `&lt;`.  To insert a ">"
    character, use the entity `&gt;`.  To insert a "&" character, use
    the entity `&amp;`.

Output parsing is used by calling `self.output(str)` one or more times
to build an output stream.  You cannot split a command token over
multiple calls to `output()`; however you do not need to have start and
end command tokens in the same call to `output()`.

To finish the output stream and send it to the connected client, call
`self.send_output()`.

Finishing the output stream will perform the following actions:

 * If the last text output command in the output stream does not end
   with a newline, add a newline to it.

 * Any command tokens not ended, will be ended.  This may result in
   further commands being added to the output.

 * Cursor attributes (font, colour, etc, position) will be reset to
   their default values.


The output class defines a few object attributes which are used to
keep track of when to wrap, which commands have been started and not
yet ended, and what the default values are.

A note on the implementation of the text parser: While there are
HTML/XML parsers in the Python standard library which could be used
for the purpose, I have chosen to write my own parser, which uses
string.split().  The reasons for this are primarily because I don't
care about trying to salvage malformed text, secondly because I want
to be able to deliver more detailed error messages when the
syntax/format is not being followed, and finally because split() is
more efficient than reading data character by character.

The rest of this document describes command tokens.

`<p>text</p>`  
All text inside this token is seen as a single paragraph.  Two newline
characters are inserted where this token ends.

`<br/>` (`<br></br>`)  
Insert a single newline where this token ends.

`<colour fg=RGBA bg=RGBA>text</colour>`  
Print text in the foreground and background colours specified.  RGBA
is 4 2-digit hex numbers, for Red, Green, Blue and Alpha channel (how
transparent the colour is).  The alpha channel can be skipped, in which
case it will be assumed to be ff (255 - fully oblique).  White is
ffffffff (or just ffffff).  Black is 000000ff (or just 000000).
Either the fg or bg attribute can be skipped, but not both.

`<COLOUR>text</COLOUR>` (e.g., `<red>text</red>`)
Shorthand for `<colour fg=RGBA>text</colour>`.  Replace COLOUR and RGBA
with entries from this list: (FIXME: Complete this list based on xterm
ANSI colours)

|  COLOUR  |   RGBA   |
| -------- | -------- |
|  white   | ffffffff |
|  black   | 000000ff |
|  blue    | |
|  red     | |
|  yellow  | |
|  cyan    | |
|  magenta | |
|  orange  | |
|  grey    | |
