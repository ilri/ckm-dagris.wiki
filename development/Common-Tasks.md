# Project Root Folder

These are the basic steps we'll take every time we want to start up our VM, log in and moving to  its Web document root:

1. Open your terminal: `Ctrl+Alt+T`
2. Go to Project root directory: `cd Projects/drupal/eap`
3. Start up the VM: `vagrant up`
4. Once the VM is started, log in to the VM: `vagrant ssh`
5. Move to the web document root folder: `cd /var/www/html/eap`, this will be where we'll issue the `drush` commands.

# D7 Project Root Folder

These are the basic steps we'll take every time we want to start up our VM, log in and moving to the new D7 site document root:

1. Open your terminal: `Ctrl+Alt+T`
2. Go to Project root directory: `cd Projects/drupal/eap_d7`
3. Start up the VM: `vagrant up`
4. Once the VM is started, log in to the VM: `vagrant ssh`
5. Move to the web document root folder: `cd /var/www/html/eap_d7`, this will be where we'll issue the `drush` commands.

# Export Drupal Database

After finishing up work that affects you database, i.e. a module installation, be sure to always export your database to the `_db` folder using Drush:

1. Go through the [Basic Steps](Common-Tasks#basic-steps) above.
2. Run the Drush command to export your database, `drush sql-dump > _db/dagris_db.sql`

This will export your current database to an sql file in the `_db` folder.

**Note:** This entails that one should also import the database to Drupal after pulling in new commit as follows:

# Import Drupal Database

1. Go through the [Basic Steps](Common-Tasks#basic-steps) above.
2. Pull the new commit: `git pull origin branch-name`.
3. Drop your current database, `drush sql-drop`.
4. Then import the new one, `drush sql-cli < _db/dagris_db.sql`

# Install Contributed Modules

1. Go through the [Basic Steps](Common-Tasks#basic-steps) above.
2. Issue the following command, `drush dl module_name`
3. Enable downloaded module, `drush en module_name`

**Note:** Make sure you replace `module_name` with the name of the project/module.
