This feature can be implemented using the [Domain Access](http://www.drupal.org/project/domain) module. 

> The **Domain Access** project is a suite of modules that provide tools for running a group of affiliated sites from one Drupal installation and a single shared database. The module allows you to share users, content, and configurations across a group of sites.

Task #7 - Install and Configure Domain Access Module handles the installation and configuration of the domain access. To start work on the task, we need to create two branches:

 * sprint-1 - This will be where all the tasks under Sprint 1 will be branched from
 * task-7 - The specific branch where that task would be implemented, it is branched from the `sprint-1` branch not the `master`.

## Basic Steps

These are the basic steps we'll take every time we want to start up our VM, log in and moving to  its Web document root:

1. Open your terminal: `Ctrl+Alt+T`
2. Go to Project root directory: `cd Projects/drupal/DAGRIS`
3. Start up the VM: `vagrant up`
4. Once the VM is started, log in to the VM: `vagrant ssh`
5. Move to the web document root folder: `cd /var/www/html`, this will be where we'll issue the `drush` command to install the domain access module.

## Download Domain Access Module:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Download the domain access module, `drush dl domain`

This will download the Domain Access module suite. Before you can enable the modules, however, there is some ground work we need to do.

## Host and VM Server Configuration

You need to make sure that you machine would be able to route the country domains to your VM. You do this in [similar fashion](https://github.com/ilri/DAGRIS/wiki/Configuring-our-Virtual-Server#edit-etchosts-on-host-machine) to how we routed `dagris.local` to our VM.

** Point 3 sub-domains to the VM from Host

1. Open the terminal, `Ctrl+Alt+T`.
2. Open the `/etc/hosts` file of the host, `sudo gedit /etc/hosts`.
3. Add the following line right under the previously added entry, `192.168.33.10 dagris.local` the following three (you can add others later):

  * `192.168.33.10 eth.dagris.local` for Ethiopia
  * `192.168.33.10 ken.dagris.local` for Kenya
  * `192.168.33.10 vnm.dagris.local` for Vietnam

4. Save `Ctrl+S`, and close file.

** Instruct VM to handle the sub-domains

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
3. Open the `/etc/hosts` file of the host, `sudo vim /etc/hosts`.
4. Add the following line right under the previously added entry, `127.0.0.1 dagris.local` the following three (you can add others later):

  * `127.0.0.1 eth.dagris.local` for Ethiopia
  * `127.0.0.1 ken.dagris.local` for Kenya
  * `127.0.0.1 vnm.dagris.local` for Vietnam

5. Save and close file, `Esc` then `:wq`. 
6. Next do edit the Apache config file to handle any subdomain. Open the `sites-available` configuration
  `sudo vim /etc/apache2/sites-available/000-default.conf` 
7. Add the following line just after the `ServerName dagris.local` entry, `ServerAlias *.dagris.local`.
8. Save and close file, `Esc` then `:wq`. 
9. Restart Apache Web Server for it to pick up the changes, `sudo service apache2 restart`.

## Install Domain Access

As reference you can read the `INSTALL.txt` file in the root directory of the Domain Access module.

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Enable the Domain Access suite using Drush: `drush en domain* --uri="http://dagris.local/"`
3. This might give out errors but no worries! To enable Domain Access we need to reference Domain Access' own `settings.inc`. In order to do that open up the project files on you machine with your favorite editor, mine is [SublimeText 3](http://www.sublimetext.com/3) and the open the file `sites/default/settings.php` and include the following line at the end of the file:

```
/**
 * Add the domain module setup routine.
 */
include DRUPAL_ROOT . '/sites/all/modules/domain/settings.inc';
```
4. We need to clear our Drupal cache at this point, run the following: `drush cc`.
5. To make sure the `domain` module is installed properly you can run: `drush pmi domain`, this will output the status of the module.

So now we've installed Domain Access, it time to configure it.

## Configure Domain Access

Before we can go into that, we will diverge and install one useful module and disable one core module. The module to be installed is the [Admin Menu](https://drupal.org/project/admin_menu) that is very useful for navigating our Drupal backend when logged in as an Admin. So install Admin Menu:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Download the module using Drush, `drush dl admin_menu`.
3. Enable the module, `drush en admin_menu`.
4. Disable the core `Toolbar` module (has the same function as Admin Menu but the latter is better), `drush dis toolbar`.

Now coming back to our main task here, lets configure Domain Access to handle our 3 new domains: `eth.dagris.local`, `ken.dagris.local` and `vnm.dagris.local`. 

1. Using you browser, go to `http://dagris.local/`.
2. Log in, using the admin credentials, User: admin, Pass: pass.
3. Once logged in the our new and shinny Admin Menu, navigate to  `Structure > Domain > Create Domain`.
4. First create the domain for Ethiopia:
  *  **Domain:** eth.dagris.local
  *  **Name:** DAGRIS Ethiopia
  *  Keep everything else the same.
5. Save the domain record using the button at the bottom of the form.

This creates the domain for the Ethipian DAGRIS site, please do the same for the Kenyan and Vietnamese ones. Alternatively you can use Drush to add the domains as follows:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Run the following commands: 
   * `drush domain-add ken.dagris.local 'DAGRIS Kenya'`
   * `drush domain-add vnm.dagris.local 'DAGRIS Vietnam'`

Once you are done adding those domains, you can see that all four sites are now active by navigating to the following links using your browser:

* http://dagris.local
* http://eth.dagris.local
* http://ken.dagris.local
* http://vnm.dagris.local

This concludes the installation and preliminary configuration of Domain Access, that enables the Multi-Site feature request.

## Export your Database

After finishing up work that affects you database, i.e. a module installation, be sure to always export your database to the `_db` folder using Drush:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Run the Drush command to export your database, `drush sql-dump > _db/dagris_db.sql`

This will export your current database to an sql file in the `_db` folder.

**Note:** This entails that one should also import the database to Drupal after pulling in new commit as follows:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Sprint-1#basic-steps).
2. Pull the new commit: `git pull origin branch-name`.
3. Drop your current database, `drush sql-drop`.
4. Then import the new one, `drush sql-cli < _db/dagris_db.sql`

## Commit changes made to Git

The last thing to do is commit our changes to git and push them to our GitHub remote repo. This should also include the newly created branches as well.

** To Commit changes locally:

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to you project folder, `cd Projects/durpal/DAGRIS`.
3. See what has been done, `git status`
4. You will see that there are two folder that have been added but not tracked by git: 

   ```
# On branch task-7
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#	sites/all/modules/admin_menu/
#	sites/all/modules/domain/
   ```
5. So we need to add those to git: `git add .`, the dot tells git to add everything that has not been added.
6. Then we'll do our commit: `git commit -am "Install and Configure Domain Access Closes #7"` 

**Note:** The `Closes #7` means that we're automatically closing the task we've been working on that, is [Install and Configure Domain Access Module #7](https://github.com/ilri/DAGRIS/issues/7).

** Merge the `task-7` branch to the `sprint-1` branch

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to you project folder, `cd Projects/durpal/DAGRIS`.
3. Switch to Sprint-1 branch, `git checkout sprint-1`.
4. Merge Task-7 branch to Sprint-1 branch, `git merge task-7`.
5. See the changes, `git log` you will see our latest commit at the top.

## Push our Local Branches

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to you project folder, `cd Projects/durpal/DAGRIS`.
3. We should always do a pull first but since the branches are only found locally now, we can just push:

  `git push -u origin sprint-1`

   and of course our `task-7` branch as well:

   `git checkout task-7`
  
   `git push -u origin task-7`

This should seal the deal!