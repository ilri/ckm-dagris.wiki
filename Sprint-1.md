This page will discuss all the work that is to be done in the first Sprint in as much detail as possible. The Project Backlog Items that are planned to be implemented in this Sprint are:

* [#1 Support for Multiple Sites per Country](https://github.com/ilri/DAGRIS/issues/1)
* [#2 Implement all features of the current classic ASP DAGRIS application #2
](https://github.com/ilri/DAGRIS/issues/2)
* [#4 Integrate with third-party web services](https://github.com/ilri/DAGRIS/issues/4)

# Support for Multiple Sites per Country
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

1. Go through the [Basic Steps]().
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

1. Go through the [Basic Steps]()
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

1. 


