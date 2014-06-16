> NetBeans is an integrated development environment (IDE) for developing primarily with Java, but also with other languages, in particular PHP, C/C++, and HTML5. It is also an application platform framework for Java desktop applications and others.

To install Netbeans (this is on the local machine not the virtual) we need to install the official [Oracle Java](http://www.java.com/) first. Although this implementation is not strictly opensource, we can still use it by adding third part software sources on Ubuntu as follow:

1. Open the terminal, `Ctrl+Alt+T`.
2. Add the third part software source, run the command `sudo add-apt-repository ppa:webupd8team/java`
3. Update your sources, `sudo apt-get update`
4. Install Java, `sudo apt-get install oracle-java7-installer`, this will take a while.
5. Once that installation finishes, check if Java is installed properly but running the command, `java -version`.

## Download and Install Netbeans

1. [Download](https://netbeans.org/downloads/) the latest Netbeans, the PHP/HTML5 version is adequate for our purposes.
2. Once the download finishes, the Netbeans installer would be found in the Downloads folder, usually. We need to make sure it is an executable file.
   * Open the termina, `Ctrl+Alt+T`.
   * Move to the file location, `cd Downloads/`
   * Make it executable, `chmod +x netbeans-8.0-php-linux.sh` (if the 8.0 is the version you've downloaded.
   * Run the installer, `./netbeans-8.0-php-linux.sh`
   * This will start the GUI for the installer just follow on screen instruction and finish up the installation. 

**To Check to see if Netbeans is stalled properly, hit the `Super` key and type in Netbeans you should see Netbeans as the first item to select.**
