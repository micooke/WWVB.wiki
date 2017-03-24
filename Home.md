# WWVB transmitter and support libraries
Arduino based WWVB transmitter
Authors: Mark Cooke (@micooke), Martin Sniedze (@mr-sneezy)

# Phoenix Time / To be abandoned - Mar 2017
Thanks for the stars and comments / its not you its me / im leaving you for a repository that is lower maintenance and understands my needs...

This library became pretty difficult to maintain - because i was doing everything :)

Ive decided to simplify this library, add JJY, carrier frequencies of 40kHz or 60kHz and use third party (superior) libraries to perform time syncing and clock functions. 

Keep an eye out for the new library (which i will link here) called wwvb_jjy. The new library WILL have a much simpler interface and may give me the opportunity to investigate Fast PWM on the esp8266 so i can use ntp as a time sync option.