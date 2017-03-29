To install yggdrasil

Use git to clone your copy of yggdrasil on to your server or development environment

## # To Run
After install point your browser to the url where yggdrasil is installed.

An installation scripts is showing up, fill in all the details.

If for some reason the installation went wrong, and you need to rerun - delete the file database.php - it's located in the folder app->config

## Enable .htaccess 
You need to enable .htaccess to run the app, rename .htaccess-install to .htaccess

yggdrasil uses custom urls, to login to the backend you would do something like this - http://localhost/yggdrasil/admin/users/login - default in CodeIgniter is http://localhost/yggdrasil/index.php/admin/users/login

Enabling the mod_rewrite and .htaccess is required.

You would need to have your Apache server enable mod_rewrite.

You may need to edit the .htaccess file, if you have installed in a subdirectory, adding rebase and point to the subdirectory.

## configure
Yggdrasil is pre configured, if you need to tweak any values for yggdrasil, the config files are located in app->config

## user session
If you get an error like this after the install, if you have Apache error reporting switched on.
A PHP Error was encountered
Severity: Warning
Message: touch(): Unable to create file ci_sessions/yggdrasil837ec5754f503cfaaee0929fd48974e7287631071120f5b3fbc40adf6ee3f6a816678abd because No such file or directory
Filename: drivers/Session_files_driver.php

This means you can not write session file, you need to change the permission for directory ci_sessions `chmod 775 ci_sessions`

Default the session data is written to the file system, you can change that in the config file - go to app->config directory, open up the file config.php and look around line 373.

$config['sess_driver'] = 'files';

You can change where the session data is written to, 'sess_driver' the storage driver you can use are: files, database, redis, memcached






