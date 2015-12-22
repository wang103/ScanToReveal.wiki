Welcome to the ScanToReveal wiki!

This simple web service is hosted by AWS - elastic beanstalk:
http://scan-to-reveal-app-dev.elasticbeanstalk.com/stv/

Mobile client apps will be created to interact with this web service in the future.
For now, you can play with it using a web browser.

To register a new user:
http://scan-to-reveal-app-dev.elasticbeanstalk.com/stv/new_usr

To login:
Send a post request with 'username' field and 'password' field to
http://scan-to-reveal-app-dev.elasticbeanstalk.com/stv/login_usr/

To submit a new message:
http://scan-to-reveal-app-dev.elasticbeanstalk.com/stv/new_msg/

Write down the 'qr_str', and view the message at:
http://scan-to-reveal-app-dev.elasticbeanstalk.com/stv/msg/<qr_str>