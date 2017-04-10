When creating libraries (or anything that requires configuration values) for our applications, we often need to use configuration parameters in order for it to be able to perform its tasks. When doing so, we can use the snippet shown below to obtain the configuration values.


     $value = $this->config->item('some_item');

This is fine, if we have just a couple of configuration parameters, but when we need to extract a dozen configuration parameters or so, loading values this way can be very annoying. Wouldn’t it be great to load every parameter like the array we use in the configuration file? In order to do just that you need to load it in the following way.

    $this->load->config(  'config_file', true ); $options  =  $this->config->item(  'config_file'  ); $options['some_item'];

And with that single line, our entire configuration file will be placed in the $options array. And to further sweeten the deal, using this technique also makes sure you avoid the name collision problem in configuration files. This way, your parameters can be named anything you’d like without worrying about other configuration files.

 