The need to send HTML emails through your app is omnipresent, be it a newsletter or some automatic welcome message. Usually, you’d do this by hand coding the corresponding HTML in the message parameter of our email object (been there, done that).
 
In your application’s views folder, create a folder called emails and place any HTML email you’d like to send inside it, with the corresponding structure to be rendered by email clients. And now, in the method where you shoot off the emails, you can use the following code:
 

    public function send_mail() {
       $this->load->library( 'email' );
       $this->email->from( 'jdoe@gmail.com', 'John Doe' );
       $this->email->to( 'jane_doe@gmail.com' );
       $this->email->subject( 'Some subject' );
       $this->email->message( $this->load->view( 'emails/message', $data, true ) );
       $this->email->send();
    }

A couple of important things to keep in mind when using this technique:
* The email library must be set up to be able to send HTML emails
* The data object used when loading the view should contain the options used in the view

With this approach, we’re using the built-in functionality of retrieving the content of a view file instead of sending it to the output class by setting the third parameter to true when loading the view.
 
