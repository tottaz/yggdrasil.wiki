Yggdrasil comes with several base controllers to extend that allow you to tap into existing functionality. You can extend the Yggdrasil base controllers by extending the controller class in your controllers:

    class Media extends Admin_Controller
    {
        public function __construct()
    }

## My_Controller

My_Controller is what the controllers below extend, so if you are using Public_Controller or Admin_Controller, the functionality of My_Controller is already included. My_Controller does the following:

* Checks for the SITE_REF constant to make sure the site is set up
* Sets the dbprefix to the SITE_REF
* Defines the CURRENT_LANGUAGE constant
* Loads the user login system
* Collects data about the current user into $this->current_user
* Handles permissions based on the module and user
* Sets the output profiler based on the preference

## Public_Controller
Used for front-end controllers, the Public_Controller class will run the following processes before your controller:

* Calls the public_controller event
* Checks to see if the site is disabled, and puts up the site disabled setting in the mean time
* Loads the site theme and sets the theme paths
* Sets up the APPPATH_URI and BASE_URI javascript variables
* Loads variables from the variable module
* Loads theme options

## Admin_Controller
Used for all admin controllers. Will do the following:

* Checks to see if the user has control panel access
* Sets request to HTTPS if desired
* Sets the admin theme and loads the necessary paths
* Sets the template enable_parser option to false. Set this back to true to use Yggdrasil tags in your admin views.