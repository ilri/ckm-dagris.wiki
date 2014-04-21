Once we have cloned the DAGRIS project to our machine, we are now ready to start our virtual server to configure it for development. Here we will do two major things; one is to install missing components such as [PHP graphics library gd](http://www.php.net/manual/en/book.image.php) and [Drush: The Drupal Scripting Tool](https://github.com/drush-ops/drush).

Second we will configure the web server on our Virtual Machine to handle custom domains, e.g. http://dagris.local/. This will also be done on the host (actual machine).

# Install php5-gd library

1. The first thing to do here is to log into the Virutal via `vagrant ssh`, but before we can issue the command make sure you are on the root directory of our project.
   * Open the terminal, `Ctrl+Alt+T`
   * Go to Project Directory, `cd Projects/drupal/DAGRIS`
   * Fire up virtual server, `vagrant up`
   * Then log in, `vagrant ssh`
2. This will place you in the home directory of the vagrant user on the server, `/home/vagrant`, this user has `sudo` privilege so you can install anything with our requiring a password. To install php5-gd, run the command:

   `sudo apt-get install php5-gd`

# Install Drush

1. First install [Composer](https://getcomposer.org/), a dependency manager for PHP, while still logged into the virtual server: 
   * run the command, `curl -sS https://getcomposer.org/installer | php`
   * then, `sudo mv composer.phar /usr/local/bin/composer`
   * to make sure that Composer has been properly installed, run the command, `composer -v`
2. To install the stabel 6.* Drush using Composer:
   * run the command, `composer global require drush/drush:6.*`
   * once this finishes, check to see if drush is installed by simply running the command, `drush` which will list all of the drush command in the terminal.




 