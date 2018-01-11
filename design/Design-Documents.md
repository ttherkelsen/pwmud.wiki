The pwmud project has 3 goals:

1) Provide a server environment similar to that found in olskool LPC MUD engines such as DGD or MudOS, except all code is Python.  In short, this means an engine that deals with OS interface, a library for standard behaviour, and finally, specific game objects storing game state.

2) Full persistence.  What I mean with this, is that if you restart a MUD running pwmud, the state of all objects will be the same after the restart as it was before.  While not currently in scope, hotbooting (connected users do not get disconnected during the restart) would be nice to have as well.

3) Provide a client, written in Javascript using HTML5 WebSockets and 2D Canvas APIs.

Why have I embarked on this one-man-army hobby project?  The market for text/ascii based games is pretty small -- a quick survey of the thousands of games on Steam lists only a few games with a text/ascii look-and-feel.

The answer is simple, coding is my creative outlet, and this project will provide a near-limitless source of both Python and Javascript code to write.

Please consult the sidebar on the right for further topics.