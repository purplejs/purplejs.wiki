PurpleJS can be used in your existing J2EE web-application using the servlet extension. To add this extension, please update your gradle build with the following dependency:

    compile 'io.purplejs:purplejs-servlet:1.0.0'

### Servlet mapping

To use PurpleJS in your application, you can add the servlet in your ``web.xml`` file as shown below.

    <web-app>
       ...
    </web-app>

### Init parameters

Servlet settings can be configured using servlet init parameters. Here's a list of all valid init-parameter names:

* ``resource`` - Path for the main javascript to execute.
* ``devMode`` - Indicate that the servlet should be running in dev-mode. It will then check for modifications and reload the javascript on-the-fly.
* ``devSourcePaths`` - Source paths to scan when using dev-mode. 
* ``config.*`` - All init-parameters that starts with ``config.`` will be set as custom config parameters to the PurpleJS runtime.
