> Vagrant is free and open-source software for creating and configuring virtual development environments.[1] It can be considered a wrapper around virtualization software such as VirtualBox and configuration management software such as [Chef](http://en.wikipedia.org/wiki/Chef_(software)), [Salt](http://en.wikipedia.org/wiki/Salt_(software)) and [Puppet](http://en.wikipedia.org/wiki/Puppet_(software)).

We will be using Vagrant mainly for creating our Virtual Development Server, which is an Ubuntu 14.04 Server based [LAMP stack](http://en.wikipedia.org/wiki/LAMP_(software_bundle)). To install Vagrant on your machine:

1. Download the latest [Vagrant binary](http://www.vagrantup.com/downloads.html) for your version of Ubuntu.
2. Once the download finishes and assuming you have donwloaded the [AMD64](https://dl.bintray.com/mitchellh/vagrant/vagrant_1.5.3_x86_64.deb) version, open the terminal, `Ctrl+Alt+T`, 

3. Then run `sudo dpkg -i Downloads/vagrant_1.5.3_x86_64.deb` in the terminal.
4. To check if vagrant is installed properly, in the terminal run `vagrant --version`.