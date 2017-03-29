Yggdrasil comes with a number of modules

## Core Modules

The main modules are Users, Settings, System Modules and Logs.

The Users module is built to support group management, permission settings, user login and user creation.

The Settings module is used for the configuration of the yggdrasil application features.

The module module is used to enable or disable modules in the system, it is also used when a new module is introduced as it will add the new module to the module table in the database.

The system module is used to clear cache or backup data from the database.

## Sample Modules
A few sample modules are provided, for the purpose of showing how you could extend yggdrasil.

The modules are:
* dashboard - the dashboard is a default page after login, the sample that is provided show how a dashboard could look like using [highcharts](http://www.highcharts.com/)
* calendar - sample calendar module
* itreports - this shows how to use google visualization charts, with data from stored in mysql
* newssearch - This is a news search app that uses the IBM Bluemix AlchemyAPI key - you can get a API key with a free limit upto 1,000 api events by reading this - [Getting Started with AlchemyAPI](https://console.ng.bluemix.net/docs/services/AlchemyAPI/index.html#gettingstartedtemplate) - when you have recived an Alchemy API Key - you need to go to settings, and add your new Alchemy APi key under the tab API. 
