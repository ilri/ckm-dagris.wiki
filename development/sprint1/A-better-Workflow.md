The main purpose of the DAGRIS system is to collect data and to analyze it. The data collection is done through forms; how we move about from one form to the other needs to feel as natural as possible. For this reason, our aim in the following sections is to start improving the user experience when using the system to collect data. Although, the whole process of improving the user experience would span the entire length of the project; we will start by making the form more intuitive.

##What we want to achieve
On a very high level we want to have the following:

  * [Modern Theme that provides many of the page components that we want](A-better-Workflow#bootstrap-theme)
  * [Build a data collection workflow centered around breeds](A-better-Workflow#breed-based-workflow)
  * [Allow users to add data without opening multiple pages at a time](A-better-Workflow#breed-related-data-form-modals)
  * [Provide means to easily navigate from one data set to another related data set](A-better-Workflow#related-data-links)
  * [Provide listings of registered data that is search-able](A-better-Workflow#listings)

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

Once independent content types are created, it is expected that other related content types are to be created. This is done through the use of Modal forms. From the independent content types, only `Breed` and `Breed Country` have related content types.

**Breed**
  * Breed Country
  * Breed Images
  * Breed Web Links
  * Trait

**Breed Country**
  * Breed Population

When using these modal form we should not be selecting the parent content type in the forms. To be able to auto-select and hide the parent entry, we need to [install](Common-Tasks#install-contributed-modules) a module, [Entity Reference Current](https://www.drupal.org/project/entityreference_current).

Once that is done we need to configure the related content type forms to automatically find the value of the parent entity and hide the form element. To do that:

1. Go to, `Structures > Content Types > Breed Country > Breed`
2. In the **Additional Behaviors** section, select the `Entity Reference Current` option and set the **Action** select to `Hide Field`
3. Repeat steps 1 & 2 for Breed Image, Breed Weblink and Trait (parent for these three is also Breed) and Breed Population whose parent is Breed Country.

Now we will use the `Twitter Bootstrap Modal` module to convert our Advanced Form Blocks for the related entities into Bootstrap modal pop-ups, with one minor modification.

1. Go to `Modules > Twitter Bootstrap Modal > Configure`
2. Select the `Twitter Bootstrap Modal Block` tab
3. In the **Valid jQuery Classes/IDs to trigger TB Block Modal (One per line)** textarea fill in the following selector: `.region-sidebar-second .block-afb`
4. Select the default `Simple Link` option for the **Type of Twitter Bootstrap Button** select

Although highly frowned up on, we need to make one single modification to the `Twitter Bootstrap Modal` module. A single like of JavaScript that is.

1. In your DAGRIS project file system, go to `sites/all/modules/twitter_bootstrap_modal/twitter_bootstrap_modal_block/twitter_bootstrap_modal_block.js`
2. Comment out the entire line #29, and add the following `$(this).children('.node-form').wrapAll('<div class="modal-body" />');`

Adding the following line properly encapsulates our forms within modals.

[![Breed Web link Modal](images/breed_weblink_modal.png)](images/breed_weblink_modal.png)

##Related Data Links with counts

In this section we will look at how we can provide quick menu links to related data created for a breed / breed country along with the exact number of related data that has been associated with the parent content type.

In order to do this we need to create a view and also use another module to do the counting of related entries for us.

1. [Install](Common-Tasks#install-contributed-modules) the [Entity Reference Count](https://www.drupal.org/project/entityreference_count) module.
2. Add hidden count fields for Breed, go to `Structure > Content Types > Breed > Manage Fields` add the following fields:
  [![Breed Count Fields](images/breed_count_fields.png)](images/breed_count_fields.png)
3. Make sure that you select the field that references Breed from the related content types as follows:
  [![Breed Count Fields Setting](images/breed_count_fields_setting.png)](images/breed_count_fields_setting.png)
4. Do the same for Breed Countries (parent content type) and Population (child/related content type).

**Note** We need to update all Breed and Breed Country records so the counts reflect the correct number of related entries. To do mass operation on Drupal is not that straight forward and requires contributed modules. We need to [install](Common-Tasks#install-contributed-modules) the [Administration Views](https://www.drupal.org/project/admin_views) module along with dependency; [Views Bulk Operations](https://www.drupal.org/project/views_bulk_operations).

After installing these modules do the following:

1. Go to, `Content`, filter the content by choosing `Breed` from the **Type** selection.
2. Select the operation to be done all Breed entries, i.e., `Publish`.
3. Tick checkbox before the `Title` header to select all entries on the page.
4. Immediately a button will appear as the first entry of the list, labeled `Select all 922 rows in this view`.
5. Execute the operation by clicking on the `Execute` button.

  [![Mass Update Breeds](images/mass_update_breeds.png)](images/mass_update_breeds.png)

Do the same for Breed Countries as well.

Finally we will create the block view to house links to the related data:

1. Go to, 'Structure > Views > Add new View'.
2. In the new View form add the following
  * View Name: Breed Children Links
  * Show: Content
  * of Type: Breed
3. Remove the **Create a Page** selection, we want a block not a page.
4. Select the **Create a Block** option and keep the default options.
5. Click on the `Continue & edit` button.
6. On the edit view page,
  [![Breed Children Links](images/breed_children_links.png)](images/breed_children_links.png)
7. Click on the last Field, i.e., `Content: Breed Weblinks Count`
8. Choose to **Rewrite Results** by selecting `Rewrite the output of this field` checkbox and in the text area fill in the following HTML which will place a bootstrap styled list group containing links to each related entity of a given breed. It also includes the number of related entities that are registered under the parent entity.

  ```html
  <h3>Related Data</h3>
  <ul class="list-group">
    <li class="list-group-item">
      <a href="/breed/[nid]/countries">
        Breed Countries
        <span class="badge pull-right">[field_br_breed_countries_coun]</span>
      </a>
    </li>
    <li class="list-group-item">
      <a href="/breed/[nid]/images">
        Breed Images
        <span class="badge  pull-right">[field_br_breed_images_count]</span>
      </a>
    </li>
    <li class="list-group-item">
      <a href="/breed/[nid]/weblinks">
        Breed Web Links
        <span class="badge  pull-right">[field_br_breed_weblinks_count]</span>
      </a>
    </li>
    <li class="list-group-item">
      <a href="/breed/[nid]/traits">
        Trait
        <span class="badge  pull-right">[field_br_breed_traits_count]</span>
      </a>
    </li>
  </ul>
  ```

9. Click on the `Apply (all displays)` button to save.
10. Also make sure that your changes are permanently saved by clicking on the `Save` button at the top of the view edit page.

You can test you view by providing a contextual filter, the id of the Breed you want check, e.g., 3229. This will output a very simplified block but on the actual page the styling would be proper.

One last thing to do for this section is to configure the block to show on the site only on `Breed` type pages and to place it in a proper region. To do that:

1. Go to, `Structure > Blocks`.
2. Find the `Related Data - Breed` block and place in the **Primary** region. Click on the save button at the bottom of the page.
3. Click on the `Configure` link adjacent to the block.
4. Go to the **Content Types** section and select `Breed`.
5. Save the block.

This places the block on the left-hand side of the each Breed page. Do the above steps to add the `Breed Country Related Data` block.

[![Related Data Links and Modal Forms](images/related_data_links_and_modal_forms.png)](images/related_data_links_and_modal_forms.png)

##Listings
