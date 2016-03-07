Before we can go ahead and clone the DAGRIS project, we need to do a one time Github setup on our host machine which should have [git](https://github.com/ilri/ckm-dagris/wiki/Version-Control:-Git) and [SSH](https://github.com/ilri/ckm-dagris/wiki/setup/client_server_communication) installed by now.

The authoritative page for setting up Github access on you machine is found on the [official github setup documentation page](https://help.github.com/articles/set-up-git). For our purposes, however, we need to setup our global username and email as well as [generate SSH keys and add them to Github](https://help.github.com/articles/generating-ssh-keys).Without further-ado here are the steps to do exactly just that.

**Setting Git global username and password**

1. Open your terminal, `Ctrl+Alt+t`.
2. Set the global git `username` by running the command, `git config --global user.name your_github_username`
3. Set the global git `email` by running the command, `git config --global user.email your_github_email`

  **Note:** The _your_github_username_ and _your_github_email_ are placeholders for your actual github.com username and email, respectively.

**Generating SSH Keys**

1. Check if you already have SSH keys by opening your terminal, `Ctrl+Alt+T`.
2. Move to the `.ssh` directory, `cd ~/.ssh`.
3. Run the command, `ls -al`, this will list all the files in .ssh directory.
   If you have either of the files, `id_rsa.pub` or `id_dsa.pub` listed there then skip to **Adding your SSH key to Github** below.
4. Generate SSH keys by running the following command in the terminal, `ssh-keygen -t rsa -C your_github_email`. To be consistent, make sure you use the same email that you provided as the global git email on your system.
5. Then you will be asked for a **passphrase**, you should give a very good one, one that you can remember and others would have a hard time to guess. After providing your **passphrase** you get an output confirming that your keys have been saved.
6. Then you will need to add your key to the _ssh-agent_ by running the following the terminal, `ssh-add ~/.ssh/id_rsa`

**Adding your SSH key to Github**

1. Install `xclip` on your machine in order to copy the entire contents of you public key file, `~/.ssh/id_rsa.pub`, to your clipboard by opening the terminal, `Ctrl+Atl+T` and running the command `sudo apt-get install xclip`.

2. Copy the contents of the public key file by running the command, `xclip -sel clip < ~/.ssh/id_rsa.pub`.
3. Go to [Github](http://github.com) and sign in to your account.
4. In the user bar in the top-right corner of any page, click Account Settings.
5. Click on the [SSH Keys](https://github.com/settings/ssh) link in the left sidebar.
6. Click on the **Add SSH key** button.
7. In the Title field, add a descriptive label for the new key. For example, "DAGRIS Desktop".
8. In the key field, paste your key by pressing `Ctrl+V`.
9. Submit form by clicking **Add Key** button.
10. Confirm the action by entering your GitHub password.

    **Note** Please use the guide on the [official Github documentation page](https://help.github.com/articles/generating-ssh-keys#step-4-test-everything-out) to test if every works properly.
