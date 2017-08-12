- Download the repository and unpack it
- Place the lua script script_device_pass2php.lua in the lua folder of your Domoticz scripts folder
- install php, php-cli and php-apcu. The code below installs more packages, these are used in different scripts of me.  
`sudo apt-get install php7.0 php7.0-cgi php7.0-common php7.0-fpm php7.0-json php7.0-mysql php7.0-phpdbg php7.0-sqlite3 php-apcu php-common php7.0-bcmath php7.0-cli php7.0-curl php7.0-gmp php7.0-mbstring php7.0-opcache php7.0-readline php7.0-xml php-cgi`
- If you're planning on using pass2php with curl in a PHP enabled webserver place the complete secure folder in your html documents root (ex /var/www). This is the prefered way because then you can benefit from opcache.
- Update secure/pass2php with your settings.