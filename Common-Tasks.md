# Basic Steps

These are the basic steps we'll take every time we want to start up our VM, log in and moving to  its Web document root:

1. Open your terminal: `Ctrl+Alt+T`
2. Go to Project root directory: `cd Projects/drupal/DAGRIS`
3. Start up the VM: `vagrant up`
4. Once the VM is started, log in to the VM: `vagrant ssh`
5. Move to the web document root folder: `cd /var/www/html`, this will be where we'll issue the `drush` command to install the domain access module.