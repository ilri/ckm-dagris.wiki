The whole point we have done all this ground work is to install and use Drupal. When you [cloned the DAGRIS project from GitHub](https://github.com/ilri/DAGRIS/wiki/setup/cloning_the_dagris_project) a working Drupal file system has already been downloaded to you system and is now accessible using you local machine's browser when you point to http://dagris.local.

The next logical step is to setup the Drupal site on our Virtual Machine, to do this we need nothing more than one command issued through **Drush** as follows:

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to you project root directory, `mv Projects/drupal/DAGRIS`.
3. Fire up your virtual machine if it's not already running, run the command `vagrant up`
4. Then log in to the virtual machine, `vagrant ssh`.
5. In the virtual machine file system our project is copied to `/var/www/html` the default web server public folder. So move there, `cd /var/www/html`.
6. Now issue the following drush command (Select, Copy `Ctrl+C` and Paste in terminal `Ctrl+Shift+V`)

`drush si standard --account-mail=your-email-here --account-name=admin --account-pass=pass --clean-url=true --db-su=root --db-su-pw=root --db-url=mysql://root:root@localhost/dagris --site-mail=info@dagris.info --site-name=DAGRIS`

   **Note**: Please make sure you replace the _your-email-here_ placeholder with an appropriate email address.

Drush will do its magic and the DAGRIS project will be installed and configured with the Superadmin credentials; **Username:** admin and **Password:** pass.

**To make sure everything is working properly, open a browser window and point to http://dagris.local, this should show the Drupal home page.**

