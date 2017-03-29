Developers often desire different system behavior depending on whether an application is running in a development or production environment. For example, verbose error output is something that would be useful while developing an application, but it may also pose a security issue when "live".

## The ENVIRONMENT Constant

By default, Yggdrasil comes with the environment constant set to 'development'. Near the top of index.php, you will see::

    define('DEVELOPMENT', 'development');
    define('STAGING', 'staging');
    define('PRODUCTION', 'production');

    define('ENVIRONMENT', (isset($_SERVER['YGGDRASIL_ENV']) ? $_SERVER['YGGDRASIL_ENV'] : DEVELOPMENT));

In addition to affecting some basic framework behavior (see the next section), you may use this constant in your own development to differentiate between which environment you are running in.

## Effects On Default Framework Behavior

There are some places in Yggdrasil where the ENVIRONMENT constant is used. This section describes how default framework behavior is affected.

## Error Reporting

Setting the ENVIRONMENT constant to a value of 'development' will cause all PHP errors to be rendered to the browser when they occur. Conversely, setting the constant to 'production' will disable all error output. Disabling error reporting in production is a good security.

## Configuration Files

Optionally, you can have Yggdrasil load environment-specific configuration files. This may be useful for managing things like differing API keys across multiple environments. This is described in more detail in the environment section of the CodeIgniter Config Class documentation.

    Setting $_SERVER['YGGDRASIL_ENV']

The easiest way to change ENVIRONMENTS is to make your servers aware of what environment Yggdrasil expects them to be. Apache supports a SetEnv via mod_env and this can be done in your main Apache config, or you can open .htaccess in the root folder and add this line:

    SetEnv YGGDRASIL_ENV production