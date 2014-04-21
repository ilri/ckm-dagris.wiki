> Vagrant is free and open-source software for creating and configuring virtual development environments. It can be considered a wrapper around virtualization software such as VirtualBox and configuration management software such as [Chef](http://en.wikipedia.org/wiki/Chef_(software)), [Salt](http://en.wikipedia.org/wiki/Salt_(software)) and [Puppet](http://en.wikipedia.org/wiki/Puppet_(software)).

We will be using Vagrant mainly for creating our Virtual Development Server, which is an Ubuntu 14.04 Server based [LAMP stack](http://en.wikipedia.org/wiki/LAMP_(software_bundle)). To install Vagrant on your machine:

1. Download the latest [Vagrant binary](http://www.vagrantup.com/downloads.html) for your version of Ubuntu.
2. Once the download finishes and assuming you have donwloaded the [AMD64](https://dl.bintray.com/mitchellh/vagrant/vagrant_1.5.3_x86_64.deb) version, open the terminal, `Ctrl+Alt+T`, 

3. Then run `sudo dpkg -i Downloads/vagrant_1.5.3_x86_64.deb` in the terminal.
4. To check if vagrant is installed properly, in the terminal run `vagrant --version`.

### Add our Vagrant base box

The Development Box is the virtual server that will be used to host our Drupal application. Although we will be modifying the source code of our application on our local machine, we will be running it on the virtual server. Vagrant handles this for us seamlessly. Configuring our development environment in such a way allows us to run/deploy our application with little to no modification on other machines.

Creating a development box is a time taking task but once we have a [base box](http://docs.vagrantup.com/v2/getting-started/boxes.html) added on our local machine creating new development sandboxes would be a breeze.

1. To install a base box, we will be using an Ubuntu 14.04 LTS Server configured by a [member of the Vagrant Community](https://vagrantcloud.com/OlliM/ubuntu-trusty-tahr). Open the terminal, `Ctrl+Alt+T` and run:

  `vagrant box add OlliM/ubuntu-trusty-tahr`

2. Once this lengthy process finishes, you'll see that you have an Ubuntu 14.04 Server base box by running in the terminal the following:

  `vagrant box list`