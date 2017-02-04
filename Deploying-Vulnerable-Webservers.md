**Web Servers**

So far I've had good success with grabbing 14.04 Ubuntu LAMP servers and manipulating them to host vulnerable websites. Covering the OWASP Top 10 Web Application Security Risks is easily sufficient with a LAMP setup and a fantastic starting point for anyone learning web app security/attacks. Honestly replicating the attack in your own lab environment and then successfully exploiting it will provide OODLES of learning information beyond any 10 minute youtube video. Having to research what configuration file to manipulate and what default options need to be turned off (it takes some work to actually make a default LAMP server vulnerable to these attacks) is essential to understanding the attacks at a deeper level.

**Http Header Manipulation**

**Use a2enmod to enable mod_header module**

a2enmod headers

Edit apache2.conf

Header set X-Powered-By "whatever"

**Download mod_security**

apt-get install libapache2-modsecurity

Edit /etc/modsecurity/modsecurity.conf

Comment everything out except for SecRuleEngine on (first line)

Add following lines to apache.conf:

	ServerTokens Full

	SecServerSignature "whatever" --(you can alter the web server tech here...instead of "Apache/2.4.7" or "nginx"
	
 service apache2 restart.