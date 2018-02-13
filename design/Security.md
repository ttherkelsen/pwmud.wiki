The general consensus among Python developers is that you can't sandbox cPython in cPython due to the highly dynamic and introspective nature of the language.  You can only sandbox the cPython process using OS security mechanisms.

The only security mechanism I have chosen to implement is a fairly [[simple safeguard|Code-Safeguards]] against accidentally locking up the mud (since it is single-threaded by design) with infinite loops.

So how secure is your pwmud?

The short answer is, don't ever give anyone access to run custom code.  As long as the only way to interface with the MUD is through commands, the MUD remains secure.

The core lib that comes with pwmud does not have an explicit permission that allows execution of arbitrary code for this exact reason -- only superusers are allowed that privilege.  You can only be granted superuser access by editing a config file which can only be edited (from within the MUD) by superusers.  Someone allowed to run custom python code, can use the introspective nature of Python to break out of the sandboxing restrictions posed by the commands.

Of course, realistically, you are probably going to have to give some people permission to upload their own code.  My recommendation is to let each of your devs have their own instance of pwmud so that when they break the MUD (accidentally or deliberately) they only break their own copy.  Your devs would then submit code which you can review before putting into the primary copy of your MUD.