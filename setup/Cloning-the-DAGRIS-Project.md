Now that we have been able to successfully configure our git/github settings. It is time to clone the project on our local machine. To clone the DAGRIS project from Github (the initial code base for the project has already been pushed to the repository including the vagrant settings file we need to create our virtual development server).

1. Open the terminal, `Ctrl+Alt+T`.
2. Move to your project folder, this is arbitrary but it should be consistent with the way you work. For me I structure my projects under the "Projects" folder in my home directory as follows `/home/tsega/Projects/drupal/project_name`. I suggest you do the same for sake of consistency.

   So if you don't have that folder structure make sure you create it before moving there, this is easily done by running the following commands in the terminal:

   `mkdir Projects`

   `mkdir Projects/drupal`

   The last directory is automatically created when we clone the DAGRIS project.

3. Now that we have our project folder structure, go to our base folder by running the command, `cd Projects/drupal/`
4. Then finally to clone the git repository to our machine, run `git clone git@github.com:ilri/DAGRIS.git`
5. This will create a directory **DAGRIS** in our drupal folder containing the entire code base of the project including our `Vagrantfile`.