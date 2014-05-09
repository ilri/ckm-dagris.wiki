This feature includes the following tasks. 

* [Install Views Module #10](https://github.com/ilri/DAGRIS/issues/10)
* [Define content creation forms #8](https://github.com/ilri/DAGRIS/issues/8)
* [Define Taxonomies]()

# Install View Module
To implement this task do the following:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Common-Tasks#basic-steps).
2. On your machine, create a new branch, `git checkout -b task-10`
3. Use Drush to download the views module, `drush dl views`
4. Once that completes, use Drush again to install the module with its dependency, [Chaos Tools](https://drupal.org/project/ctools), `drush en views views-ui`

This will install the Views module in our Drupal project and will also alter our database. This means once we've done the installation we need to [export our database using Drush](https://github.com/ilri/DAGRIS/wiki/Support-for-Multiple-Sites-per-Country#export-your-database) to include it in our commit. 

Once we've exported our database then we're ready to commit our changes and push to remote.

1. Open the terminal, `Ctrl+Alt+T`.
2. Go to the project root folder on your machine, `cd Projects/drupal/DAGRIS`
3. View you status, `git status`. This should show that a new directory `sites/all/modules/views` has been created along with the `_db/dagris_db.sql` has been modified.
4. Commit your changes, `git commit -am "Add Views module and dependency (ctools) Closes #10"`
5. Since you're on a new branch, you will only need to push your entire branch to the remote repo, `git push -u origin task-10`

As usual, GitHub allows you to create a pull request which you should do without any delays.

# Define content creation forms

The data to be collected in DAGRIS is visualized in the following diagram below: (Click on image to get a larger view).

[![DB Diagram](https://github.com/ilri/DAGRIS/raw/master/_wiki/dagris_diagram_refined.png)](https://github.com/ilri/DAGRIS/raw/master/_wiki/dagris_diagram_refined.png)

This data model was taken from the original DAGRIS application and hence updates to this structure are to be expected. As one can tell from the design there is an interrelationship between the different entities and this in Drupal can be achieved through the use of [Entity Reference Module](https://drupal.org/project/entityreference). We will be installing this module (with its dependencies). Another module we will put to use is the [Date Module](https://drupal.org/project/date) to add a Date Widget as addition to the default Drupal widgets. 

## Install Entity Reference and Date Modules
To install these modules:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Support-for-Multiple-Sites-per-Country#basic-steps).
2. On your machine, create a new branch, `git checkout -b task-8`
3. Use Drush to download the Entity Reference module, `drush dl entityreference`
4. Once that completes, use Drush again to install the module with its dependencies, `drush en entity*`. This will prompt you to install the dependencies,please respond `y` to all to finish the installation.
5. For the Date module, likewise, issue the command, 'drush dl date`
6. Enable the Date module, `drush en date`, this should also prompt you to install dependency.

The next step is to create the content types.

## Creating Content Types
From the above diagram the following entities are identified as being a Drupal Content Type:

* Bibliography
* Breed
* Breed Country
* Breed Image
* Breed Population
* Breed Weblink
* Contact
* Trait
* Trait Type

The rest are to be considered as Drupal Taxonomy Terms. To create our the above content types we will be using Drupal's admin interface.

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Common-Tasks#basic-steps).
2. Open up your browser and go to, http://dagris.local/
3. Log in as administrator, `user: admin` and `password: pass`.
4. Using the admin toolbar go to, `Structure > Content Types > Add Content Type`.
5. For each item listed below add a new content type alone with the adjacent description:
  * Bibliography : Information to be attached as reference to breed data collected by DAGRIS. This information is found in another system, CGSpace.
  * Breed : The main focus of the DAGRIS system. Describes an animal of a particular species, found in a specific country; exhibiting defined traits.
  * Breed Country : The country in which a breed is found.
  * Breed Image : Image data of breeds to be collected from third party image hosting, Flickr.
  * Breed Population : The population of a breed in a certain country.
  * Breed Weblink : External sources of information about a particular breed.
  * Contact : The person who observed a trait and reported it.
  * Trait : A trait of a given breed.
  * Trait Type : The type under which a certain trait is grouped under.

You will notice we only created the content types without their fields. We will be creating most of the fields for each content type using Drush commands. However, we need to revisit every content type to finalize its list of fields and its inter-relationship with other content types.

## Creating Content Type Fields

To create a bulk of the fields, follow the instruction below:

1. Go through the [Basic Steps](https://github.com/ilri/DAGRIS/wiki/Common-Tasks#basic-steps).
2. Issue the following commands to create the relevant fields:

**Breed**
```
  drush field-create breed field_synonyms,text,text_field field_subgroup,text,text_field field_special_characteristics,text_long,textarea
```

**Breed Country**
```  
  drush field-create breed_country field_local_name,text,textfield field_present_use,text,textfield field_main_location,text,textfield field_risk_cause,text,textfield field_habitat,text,textfield field_environment_report,text_long,textarea field_rainfall,text,textfield field_temprature,text,textfield field_relative_humidity,text,textfield field_altitude,text,textfield field_vegetation,text,textfield field_latitude,text,textfield field_logitude,text,textfield field_bc_comment,text_long,textarea
```

**Breed Image**
```
  drush field-create breed_image field_copyright,text,textfield field_institution,text,textfield
```

**Breed Population**
```
  drush field-create breed_population field_census_year,number_integer,textfield field_report_year,number_integer,textfield  field_number_of_females,number_integer,textfield  field_number_of_males,number_integer,textfield  field_number_in_ai,number_integer,textfield  field_trend_of_females,text_long,textarea  field_population_comment,text_long,textarea
```

**Breed Weblink**
```
  drush field-create breed_weblink field_bw_description,text_long,textarea
```

**Contact**
```
  drush field-create contact field_full_name,text,textfield field_email,text,textfield field_pobox,text,textfield field_city,text,textfield field_telephone,text,textfield field_fax,text,textfield field_descriptor,text,textfield
```

**Trait**
```
  drush field-create trait field_trait_value,text,textfield field_age,number_integer,textfield field_mean,number_float,textfield field_standard_deviation,number_float,textfield field_standard_error,number_float,textfield field_size,text,textfield field_tr_comment,text_long,textarea field_management,text_long,textarea
```

**Trait Type**
```
  drush field-create trait_type field_data_type,text,textfield field_identifier_required,list_boolean,options_onoff field_age_required,list_boolean,options_onoff field_use_in_summary,list_boolean,options_onoff 
```

**Note:** Not all content types need extra fields, e.g. for `Bibliography` we are not going to add any additional fields, the default ones that are added during the creation of the content type will suffice. 