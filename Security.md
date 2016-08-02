The general consensus among Python developers is that you can't sandbox cPython in cPython due to the highly dynamic and introspective nature of the language.  You can only sandbox the cPython process using OS security mechanisms.

The only security mechanism I have chosen to implement is a fairly simple safeguard against accidentally locking up the mud (since it is single-threaded by design) with infinite loops.

So how do you secure your pwmud?  Not very, I'm afraid ;-)

The short answer is, don't ever give anyone access to run custom code.  The core lib that comes with pwmud does not have an explicit permission for the commands that allow execution of arbitrary code for this exact reason -- only superusers are allowed that privilege.