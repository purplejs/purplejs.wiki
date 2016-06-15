PurpleJS can be used in your existing J2EE web-application using the servlet extension. 


### Init parameters

Servlet settings can be configured using servlet init parameters. Here's a list of all valid init-parameter names:

* ``resource`` - Path for the main javascript to execute.
* ``devMode`` - Indicate that the servlet should be running in dev-mode. It will then check for modifications and reload the javascript on-the-fly.
* ``devSourcePaths`` - Source paths to scan when using dev-mode. 
* ``config.*`` - All init-parameters that starts with ``config.`` will be set as custom config parameters to the PurpleJS runtime.
