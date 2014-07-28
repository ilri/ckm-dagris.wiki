The main purpose of the DAGRIS system is to collect data and to analyze it. The data collection is done through forms; how we move about from one form to the other needs to feel as natural as possible. For this reason, our aim in the following sections is to start improving the user experience when using the system to collect data. Although, the whole process of improving the user experience would span the entire length of the project; we will start by making the form more intuitive.

#What do we want to achieve?
On a very high level we want to have the following:

  * [Modern Theme that provides many of the page components that we want](A-better-Form-Workflow#bootstrap-theme)
  * [Build a data collection workflow centered around breeds](A-better-Form-Workflow#breed-based-workflow)
  * [Allow users to add data without opening multiple pages at a time](A-better-Form-Workflow#breed-related-data-form-modals)
  * [Provide means to easily navigate from one data set to another related data set](A-better-Form-Workflow#related-data-links)
  * [Provide listings of registered data that is search-able](A-better-Form-Workflow#listings)

##Bootstrap Theme

One of the modern web design trends of today is the use CSS component libraries such as [Bootstrap](http://getbootstrap.com), [Foundation](http://foundation.zurb.com/) and many more. We will be using Bootstrap, since it is the most popular of such libraries and there are a lot of resources out there.

Fortunately, Drupal has a lot of contributed modules that make it easier to work with a Bootstrap based theme. The [Bootstrap](http://drupal.org/project/bootstrap) project provides us with such a resource. Please [install](Common-Tasks#install-contributed-modules) the theme to get things started.

Along with this theme we would require the, [Twitter Bootstrap Modal](http://www.drupal.org/project/twitter_bootstrap_modal), please [install](Common-Tasks#install-contributed-modules) this module as well.

##Breed Based WorkFlow

There are four 4 content types that can be filled out independently:

  * Breeds
  * Bibliographies
  * Contacts
  * Trait Types

For these content types we want to provide full page forms at meaningful paths, i.e., breed/new, contact/new etc. These forms are to hold the center content region. The default Drupal installation does not come with features that allow you to do that, there for we need to install two contributed modules:

  * [Empty Page](http://drupal.org/project/empty_page) - allow us to create an empty page with a menu callback. We need the empty page to house our content creation forms that are to be exposed as blocks.
  * [Advanced Form Block](http://drupal.org/project/) - allows us to put our content creation forms into blocks so we can place the forms anywhere we want.

By combining these two modules we will be able to have our four independent form in a full page of their own.

1. [Install](Common-Tasks#install-contributed-modules) the Empty Page and Advanced Form Block modules.
2. Create Empty Pages to hold the Form Blocks for each independent content type, using the admin toolbar go to `Structure > Empty Page Callbacks > Add Callback`.
    [![Empty Page Callbacks](images/empty_page_callbacks.png)](images/empty_page_callbacks.png)
3. Create the form blocks, using the admin toolbar go to `Advanced Form Block Settings`
    [![Advanced Form Blocks](images/breed_afb.png)](images/breed_afb.png)
    Do this for all content types.
4. Configure the newly created blocks to show only on the empty pages, go to `Structure > Blocks`. In the **disabled** blocks list find blocks similar to `Breed (Add Form Block) Type: breed` and move them to `Content` region.
5. Configure each block to only show the fields you want to show and the pages on which the form would be available. Click on the `Configure` link next to the block name.
    [![Advanced Form Blocks Settings 1](images/breed_afb_settings_1.png)](images/breed_afb_settings_1.png)
6. Set the page on which the block should be shown.
    [![Advanced Form Blocks Settings 2](images/breed_afb_settings_2.png)](images/breed_afb_settings_2.png)

Now that we have configured the independent forms to appear at their designate URL. Test how everything works by going to the following URLs:

  * Breed - http://dagris.local/breed/new
  * Bibliography - http://dagris.local/bibliography/new
  * Contact - http://dagris.local/contact/new
  * Trait Type - http://dagris.local/trait_type/new

Next we will add menu entries linking to these pages:

**Main Menu**
1. Go to, `Structure > Menu > Main Menu > Add Link`
2. First add the top level menu item:
  [![Contribute Main Menu](images/contribute_main_menu.png)](images/contribute_main_menu.png)
3. Then add the children links for all independent content type form pages:
  [![Contribute Main Menu Add Breed Link](images/contribute_main_menu_add_breed.png)](images/contribute_main_menu_add_breed.png)

**Block Menu**
We want to have a block listing the links to the above created independent content type form pages. To do this we would need to write some `HTML` and style it with Bootstrap classes.
1. Go to, `Structure > Block > Add Block`.
2. The `HTML` code to put in the block body is as follows:

  ```html
  <h4>Contribute</h4>
  <div class="list-group">
    <a  class="list-group-item" href="/bibliography/new">Add Bibliography</a>
    <a  class="list-group-item" href="/breed/new">Add Breed</a>
    <a  class="list-group-item" href="/contact/new">Add Contact</a>
    <a  class="list-group-item" href="/trait_type/new">Add Trait Type</a>
  </div>
  ```

  [![Contribute Block](images/contribute_block.png)](images/contribute_block.png)

##Related Data Form



##Related Data Links with counts


##Listings
