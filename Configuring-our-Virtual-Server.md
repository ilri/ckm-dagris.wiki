Once we have cloned the DAGRIS project to our machine, we are now ready to start our virtual server to configure it for development. Here we will do two major things; one is to install missing components such as [PHP graphics library gd](http://www.php.net/manual/en/book.image.php) and [Drush: The Drupal Scripting Tool](https://github.com/drush-ops/drush).

Second we will configure the web server on our Virtual Machine to handle custom domains, e.g. http://dagris.local/. This will also be done on the host (actual machine).

## Install php5-gd library

1. The first thing to do here is to log into the Virutal via `vagrant ssh`, but before we can issue the command make sure you are on the root directory of our project.
   * Open the terminal, `Ctrl+Alt+T`
   * Go to Project Directory, `cd Projects/drupal/DAGRIS`
   * Fire up virtual server, `vagrant up`
   * Then log in, `vagrant ssh`
2. This will place you in the home directory of the vagrant user on the server, `/home/vagrant`, this user has `sudo` privilege so you can install anything with our requiring a password. To install php5-gd, run the command:

   `sudo apt-get install php5-gd`

## Install Drush

1. First install [Composer](https://getcomposer.org/), a dependency manager for PHP, while still logged into the virtual server: 
   * run the command, `curl -sS https://getcomposer.org/installer | php`
   * then, `sudo mv composer.phar /usr/local/bin/composer`
   * to make sure that Composer has been properly installed, run the command, `composer -v`
2. Make sure Composer's global bin directory is on the system PATH (recommended):


   `sed -i '1i export PATH="$HOME/.composer/vendor/bin:$PATH"' $HOME/.bashrc`

   `source $HOME/.bashrc`

3. To install the stabel 6.* version of Drush using Composer:
   * run the command, `composer global require drush/drush:6.*`
   * once this finishes, check to see if drush is installed by simply running the command, `drush` which will list all of the drush command in the terminal.

## Configure Web Server(Apache)

In order for the web server to handle requests with custom local domains, e.g. http://dagris.local/, we need to configure it. 

1. First we need to edit our default apache2 configuration located `/etc/apache2/sites-available/000-default.conf` as follows:
  * While still connected to the virtual server, run the command `sudo vim /etc/apache2/sites-available/000-default.conf`
  * this opens up the config file in [Vim](http://en.wikipedia.org/wiki/Vim_(text_editor)), a text editor.
  * once vim opens the file press `i` to insert text
  * move to the end of the line `ServerAdmin webmaster@localhost` and press `Enter`
  * Add the following line, `ServerName dagris.local`
  * press `Esc` to go into Vim's normal mode and then key in press `:wq` to save and close file press `enter`.

2. Then edit the `/etc/hosts` file to instruct the virtual machine that the domain `dagris.local` should be handled internally as follows:
  * run command, `sudo vim /etc/hosts`
  * similar to step 1 above press `i` to insert text
  * move to the end of the line `125.0.1.1    ubuntu-14-04-beta2` and press `Enter`
  * add the following line, `125.0.0.1    dagris.local`
  * press `Esc` to go into Vim's normal mode and then key in press `:wq` to save and close file press `enter`.

3. Next step is to restart the Apache2 web server so our new configuration would be picked up:
  * run command, `sudo service apache2 restart`

## Edit `/etc/hosts` on Host Machine

This is required so as to route the requests that we make on our machine to our virtual machine.

1. Open a terminal, `Ctrl+Alt+T`.
2. Run command, `sudo gedit /etc/hosts`, which opens up the `hosts` file in [gedit](https://wiki.gnome.org/Apps/Gedit) the default text editor on Ubuntu Desktop OS.
3. Add the following line right under,`127.0.0.1	localhost`:
  `192.168.33.10   dagris.local`
4. Save `Ctrl+S`, and close file.

To check if everything works, open a web browser on your machine and point it to `http://dagris.local`. This should bring up the Drupal initial install page but please don't install it just yet. See [Installing Drupal on Virtual Machine](https://github.com/ilri/DAGRIS/wiki/Install-Drupal-on-Virtual-Machine) next. 

 