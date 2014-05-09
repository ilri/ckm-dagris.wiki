This feature includes the following tasks. 

* [Install Views Module #10](https://github.com/ilri/DAGRIS/issues/10)
* [Define content creation forms #8](https://github.com/ilri/DAGRIS/issues/8)
* [Define Taxonomies]()

# Install View Module
To implement this task do the following:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Support-for-Multiple-Sites-per-Country#basic-steps).
2. On your machine, create a new branch, `git checkout -b task-10`
2. Use Drush to download the views module, `drush dl views`
3. Once that completes, use Drush again to install the module with its dependency, [Chaos Tools](https://drupal.org/project/ctools), `drush en views views-ui`

This will install the Views module in our Drupal project and will also alter our database. This means once we've done the installation we need to [export our database using Drush](https://github.com/ilri/DAGRIS/wiki/Support-for-Multiple-Sites-per-Country#export-your-database) to include it in our commit. 

Once we've exported our database then we're ready to commit our changes and push to remote.

1. Open the terminal, `Ctrl+Alt+T`.
2. Go to the project root folder on your machine, `cd Projects/drupal/DAGRIS`
3. View you status, `git status`. This should show that a new directory `sites/all/modules/views` has been created along with the `_db/dagris_db.sql` has been modified.
4. Commit your changes, `git commit -am "Add Views module and dependency (ctools) Closes #10"`
5. Since you're on a new branch, you will only need to push your entire branch to the remote repo, `git push -u origin task-10`

As usual, GitHub allows you to create a pull request which you should do without any delays.

# Define content creation forms

The data to be collected in DAGRIS is visualized in the following diagram below:

[![DB Diagram](https://github.com/ilri/DAGRIS/raw/master/_wiki/dagris_diagram_refined.png)](https://github.com/ilri/DAGRIS/raw/master/_wiki/dagris_diagram_refined.png)