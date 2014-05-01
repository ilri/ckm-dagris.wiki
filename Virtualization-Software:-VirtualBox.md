> Oracle VM VirtualBox (formerly Sun VirtualBox, Sun xVM VirtualBox and innotek VirtualBox) is a [virtualization](http://en.wikipedia.org/wiki/Virtualization) software package for x86 and AMD64/Intel64-based computers from [Oracle Corporation](http://en.wikipedia.org/wiki/Oracle_Corporation) as part of its family of virtualization products.

To install VirtualBox on your [Ubuntu OS](https://github.com/ilri/DAGRIS/wiki/Operating-System(Desktop):-Ubuntu-14.04-LTS):

1. A library that VirtualBox depends on is missing in 14.04 so we need to fix that first. To install the library, open the terminal, `Ctrl+Alt+T` and then type in `sudo apt-get install libsdl1.2debian`. 
2. Download the latest version of VirtualBox for Ubuntu, [x86](http://download.virtualbox.org/virtualbox/4.3.10/virtualbox-4.3_4.3.10-93012~Ubuntu~raring_i386.deb) version or [AMD64](http://download.virtualbox.org/virtualbox/4.3.10/virtualbox-4.3_4.3.10-93012~Ubuntu~raring_amd64.deb). _Be sure to choose the one that suites your Operating System type._

    **Note**: The latest version of VirtualBox for Ubuntu is for the 13.10 release, but that would work just fine on 14.04.

3. Once the download finishes, Open the terminal `Ctrl+Alt+T`.
4. Then run the `.deb` installer (normally downloaded to your *Downloads* folder), `sudo dpkg -i Downloads/virtualbox-4.3_4.3.10-93012~Ubuntu~raring_amd64.deb` assuming you've downloaded the AMD64 version.
5. The installation may not finish with a success, Ubuntu will complain about missing dependencies, to install those dependencies: `sudo apt-get -f install`.
6. Once the installation finishes, make sure VirtualBox is installed by searching for it on [Unity Dash](http://en.wikipedia.org/wiki/Unity_(user_interface)). Easily done by hitting the `Super` key and trying `VirtualBox`.

