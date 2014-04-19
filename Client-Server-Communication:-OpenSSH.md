> **OpenSSH** is a freely available version of the Secure Shell (SSH) protocol family of tools for remotely controlling, or transferring files between, computers.

OpenSSH(client) comes pre-installed on Ubuntu 14.04([already installed](https://github.com/ilri/DAGRIS/wiki/Operating-System(Desktop):-Ubuntu-14.04-LTS)), in case it is not on your system follow the steps below: 

1. Open a terminal window by pressing `Ctrl + Alt + t`.
2. Update Ubuntu software sources `sudo apt-get update`
3. Install OpenSSH client `sudo apt-get install openssh-client`
4. Check if OpenSSH is installed properly `ssh --version`