PurpleJS can be used in your existing J2EE web-application using the servlet extension. 

* ``resource`` - Path for the main javascript to execute.
* ``devMode`` - Indicate that the servlet should be running in dev-mode. It will then check for modifications and reload the javascript on-the-fly.
* ``devSourcePaths`` - Source paths to scan when using dev-mode. 
* ``config.*`` - All init-parameters that starts with ``config.`` will be set as custom config parameters to the PurpleJS runtime.
