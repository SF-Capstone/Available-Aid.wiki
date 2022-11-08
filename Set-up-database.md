# To set up a mongodb environment you will need to install the development environment first
[development envuronment](https://github.com/SF-Capstone/Available-Aid/wiki/Setting%20up%20the%20development%20environment)

# Step 1– Install Mongo DB
[linux]

`curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
sudo apt update
sudo apt install mongodb`

[mac](https://www.youtube.com/watch?v=4crXgQZG4W8&t=1s)

[windows]

# Step 2– Install the Laravel MongoDB PHP Extension
Run the following command in your computer terminal:

`sudo pecl install mongodb`


You will also need to ensure that the mongodb extension is enabled in your php.ini file. The location of your php.ini file will vary depending on your operating system. Add the following line to your php.ini file:

`extension=mongodb.so`


The path maybe  /usr/local/etc/php/7.4(this is your php version)/php.ini

# Step 6-Download Jenssegers Library to make connections with MongoDB


~/Available-Aid


$composer require jenssegers/mongodb --ignore-platform-reqs