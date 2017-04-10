Pass parameters to our library from either a configuration file or an options array when loading it. Maybe we’re using the same library in different parts of our application and the config options cannot be the same for each use case. To be able to do this, place a private _options member in you library and use a constructor like the following.


    private $_options = array();

    public function __construct($options = array()) {
       if ( is_empty($options ) ) { 
          $this->load->config ( 'config_file', true );
          $options = $this->config->item( 'config_file');
       }
       $this->_options = $options;
    }

After this, you can access your parameters through the private _options array within your library, and, just like the previous example, you’ve avoided name collision problems with the keys in your configuration files.