This feature includes the following tasks.

* [Install Views Module #10](https://github.com/ilri/ckm-dagris/issues/10)
* [Define content creation forms #8](https://github.com/ilri/ckm-dagris/issues/8)
* [Define Taxonomies]()

# Install View Module
To implement this task do the following:

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. On your machine, create a new branch, `git checkout -b task-10`
3. Use Drush to download the views module, `drush dl views`
4. Once that completes, use Drush again to install the module with its dependency, [Chaos Tools](https://drupal.org/project/ctools), `drush en views views-ui`

This will install the Views module in our Drupal project and will also alter our database. This means once we've done the installation we need to [export our database using Drush](support_for_multiple_sites_per_country#export-your-database) to include it in our commit.

Once we've exported the database then we're ready to commit our changes and push to remote.

1. Open the terminal, `Ctrl+Alt+T`.
2. Go to the project root folder on your machine, `cd Projects/drupal/DAGRIS`
3. View you status, `git status`. This should show that a new directory `sites/all/modules/views` has been created along with the `_db/dagris_db.sql` has been modified.
4. Commit your changes, `git commit -am "Add Views module and dependency (ctools) Closes #10"`
5. Since you're on a new branch, you will only need to push your entire branch to the remote repo, `git push -u origin task-10`

As usual, GitHub allows you to create a pull request which you should do without any delays.

# Define content creation forms

The data to be collected in DAGRIS is visualized in the following diagram below: (Click on image to get a larger view).

[![DB Diagram](images/dagris_diagram_refined.png)](images/dagris_diagram_refined.png)

This data model was taken from the original DAGRIS application and hence updates to this structure are to be expected. As one can tell from the design there is an interrelationship between the different entities and this in Drupal can be achieved through the use of [Entity Reference Module](https://drupal.org/project/entityreference). We will be installing this module (with its dependencies). Another module we will put to use is the [Date Module](https://drupal.org/project/date) to add a Date Widget as addition to the default Drupal widgets.

## Install Entity Reference
To install these modules:

1. Go through the [Basic Steps](Support-for-Multiple-Sites-per-Country#basic-steps).
2. On your machine, create a new branch, `git checkout -b task-8`
3. Use Drush to download the Entity Reference module, `drush dl entityreference`
4. Once that completes, use Drush again to install the module with its dependencies, `drush en entity*`. This will prompt you to install the dependencies,please respond `y` to all to finish the installation.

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
* Study Location
* Trait
* Trait Age
* Trait Identifier
* Trait Quantitative Value
* Trait Type

The rest are to be considered as Drupal Taxonomy Terms. To create our the above content types we will be using Drupal's admin interface.

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. Open up your browser and go to, http://dagris.local/
3. Log in as administrator, `user: admin` and `password: pass`.
4. Using the admin toolbar go to, `Structure > Content Types > Add Content Type`.
5. For each item listed below add a new content type alone with the adjacent description and set the title field as well:
    * **Bibliography**
      * Description: Information to be attached as reference to breed data collected by DAGRIS. This information is found in another system, CGSpace.
      * Title field label: Title
    * **Breed**
      * Description: The main focus of the DAGRIS system. Describes an animal of a particular species, found in a specific country; exhibiting defined traits.
      * Title field label: Name
    * **Breed Country**
      * Description: The country in which a breed is found.
      * Title field label: Local Name
    * **Breed Image**
      * Description: Image data of breeds to be collected from third party image hosting, Flickr.
      * Title field label: Caption
    * **Breed Population**
      * Descriptioin: The population of a breed in a certain country.
      * Title field label: Size
    * **Breed Weblink**
      * Description: External sources of information about a particular breed.
      * Title field label: URL
    * **Contact**
      * Description: The person who observed a trait and reported it.
      * Title field label: First Name
    * **Study Location**
      * Description: The country location at which a given trait has been studied.
      * Title field label: Name
    * **Trait**
      * Description: A trait of a given breed.
      * Title field label: Identifier
    * **Trait Age**
      * Description: The age at which a trait has been observed.
      * Title field label: Value
    * **Trait Identifier**
      * Description: The identifier related to a trait.
      * Title field label: Value
    * **Trait Quantitative Value**
      * Description: Measurable trait values, with their related data.
      * Title field label: Size
    * **Trait Type**
      * Description: The type under which a certain trait is grouped under.
      * Title field lable: Name

You will notice we only created the content types without their custom fields. We will be creating the remaining fields for each content type using Drush commands. However, we need to revisit every content type to finalize its list of fields and its inter-relationship with other content types and edit labels of these generated fields.

## Creating Content Type Fields

To create a bulk of the fields, follow the instruction below:

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. Issue the following commands to create the relevant fields:

**Bibliography**
```
drush field-create bibliography field_control,text,text_field
                                field_origin,text_long,textarea
                                field_database_mfn,text,text_field
                                field_sources,text,text_field
                                field_ilri_pub_category,text,text_field
                                field_bar_code_document_id,text,text_field
                                field_author,text,text_field
                                field_author_variant,text,text_field
                                field_first_author_address,text_long,textarea
                                field_corporate_author,text,text_field
                                field_subtitle,text,text_field
                                field_parallel_titles,text,text_field
                                field_title_in_english,text,text_field
                                field_author_source,text,text_field
                                field_corporate_source,text,text_field
                                field_title_source,text,text_field
                                field_series,text,text_field
                                field_series_title_other,text,text_field
                                field_volume_part_number,text,text_field
                                field_issn,text,text_field
                                field_languages_text,text_long,textarea
                                field_languages_summary,text_long,textarea
                                field_publisher,text,text_field
                                field_place,text,text_field
                                field_publication_year,text,text_field
                                field_physical_description,text_long,textarea
                                field_collation_notes,text_long,textarea
                                field_edition,text,text_field
                                field_isbn,text,text_field
                                field_conference_name,text,text_field
                                field_conference_place,text_long,textarea
                                field_conference_date,text,text_field
                                field_thesis,text,text_field
                                field_patent_country,text,text_field
                                field_subject_code,text,text_field
                                field_record_type_from_document,text,text_field
                                field_descriptors,text_long,textarea
                                field_proposed_descriptors,text_long,textarea
                                field_cabi_descriptors,text_long,textarea
                                field_abstract,text_long,textarea
                                field_notes,text_long,textarea
                                field_url,text,text_field
```

**Breed**
```
  drush field-create breed field_ref_br_group,entityreference,autocomplete
                           field_synonyms,text,text_field
                           field_subgroup,text,text_field
                           field_br_origin,text_long,textarea
                           field_br_habitat,text_long,textarea
                           field_br_main_location,text_long,textarea
                           field_special_characteristics,text_long,textarea
```

**Breed Country**
```
  drush field-create breed_country field_ref_breed,entityreference,autocomplete
                                   field_ref_bc_country,entityreference,autocomplete
                                   field_main_location,text,textfield
                                   field_present_use,text,textfield
                                   field_ref_bc_risk_status,entityreference,autocomplete
                                   field_risk_cause,text,textfield
                                   field_habitat,text,textfield
                                   field_environment_report,text_long,textarea
                                   field_rainfall,text,textfield
                                   field_temprature,text,textfield
                                   field_relative_humidity,text,textfield
                                   field_altitude,text,textfield
                                   field_vegetation,text,textfield
                                   field_latitude,text,textfield
                                   field_logitude,text,textfield
                                   field_bc_comment,text_long,textarea
```

**Breed Image**
```
  drush field-create breed_image field_ref_img_breed,entityreference,autocomplete
                                 field_img_url,text,textfield
                                 field_img_copyright,text,textfield
                                 field_img_institution,text,textfield
                                 field_img_description,text_long,textarea
                                 field_img_date,text,textfield
```

**Breed Population**
```
  drush field-create breed_population field_ref_bp_breed_country,entityreference
                                      autocomplete
                                      field_ref_bp_bibliography,entityreference,autocomplete
                                      field_census_year,number_integer,textfield
                                      field_report_year,number_integer,textfield
                                      field_number_of_females,number_integer,textfield
                                      field_number_of_males,number_integer,textfield
                                      field_number_in_ai,number_integer,textfield
                                      field_trend_of_females,text_long,textarea
                                      field_bp_published,text,textfield
                                      field_bp_comment,text_long,textarea
```

**Breed Weblink**
```
  drush field-create breed_weblink field_ref_bw_breed,entityreference,autocomplete
                                   field_bw_description,text_long,textarea
                                   field_bw_summary,text_long,textarea
```

**Contact**
```
  drush field-create contact field_ct_last_name,text,textfield
                             field_ct_email,text,textfield
                             field_ct_pobox,text,textfield
                             field_ct_city,text,textfield
                             field_ct_phone,text,textfield
                             field_ct_fax,text,textfield
                             field_ref_ct_country,entityreference,autocomplete
```

**Study Location**
```
  drush field-create study_location field_sl_code,text,textfield
                                    field_ref_sl_country,entityreference,autocomplete
                                    field_ref_sl_mc,entityreference,autocomplete
                                    field_sl_longitude,text,textfield
                                    field_sl_latitude,text,textfield
                                    field_sl_altitude,text,textfield
                                    field_sl_temperature,text,textfield
                                    field_sl_rainfall,text,textfield
                                    field_sl_elevation,text,textfield
                                    field_sl_vegetation,text,textfield
                                    field_sl_soil_type,text,textfield
                                    field_sl_comment,text,textfield
```

**Trait**
```
  drush field-create trait field_ref_tr_breed,entityreference,autocomplete
                           field_ref_tr_trait_type,entityreference,autocomplete
                           field_ref_tr_bibliography,entityreference,autocomplete
                           field_ref_tr_breed_country,entityreference,autocomplete
                           field_ref_tr_contact,entityreference,autocomplete
                           field_ref_tr_mc,entityreference,autocomplete
                           field_ref_tr_sex,entityreference,autocomplete
                           field_tr_value,text,textfield
                           field_tr_age,text,textfield
                           field_tr_mean,number_float,textfield
                           field_tr_standard_deviation,number_float,textfield
                           field_tr_standard_error,number_float,textfield
                           field_tr_size,text,textfield
                           field_tr_comment,text_long,textarea
                           field_tr_management,text_long,textarea
                           field_tr_location,text,textfield
                           field_tr_published,list_boolean,options_onoff
```

**Trait Age**
```
  drush field-create trait_age field_ref_ta_trait,entityreference,autocomplete
```

**Trait Identifier**
```
  drush field-create trait_identifier field_ref_ta_trait,entityreference,autocomplete
```

**Trait Quantitative Value**
```
  drush field-create trait_quantitative_value field_ref_tqv_trait,entityreference,autocomplete
                                              field_tqv_mean,number_float,textfield
                                              field_tqv_sd,number_float,textfield
                                              field_tqv_se,number_float,textfield
```

**Trait Type**
```
  drush field-create trait_type field_data_type,text,textfield
                                field_identifier_required,list_boolean,options_onoff
                                field_age_required,list_boolean,options_onoff
                                field_use_in_summary,list_boolean,options_onoff
```

**Note:** The command need to in one line with only a space between field definitions. Not all content types need extra fields, e.g. for `Bibliography` we are not going to add any additional fields, the default ones that are added during the creation of the content type will suffice.

# Define taxonomy term forms

Similarly we define the forms we need to fill in the taxonomy terms. The list of taxonomy terms is as follows:

* Breed Group
* Breed Species (or simply Species)
* Country
* Document Type
* Management Condition
* Region
* Risk Status
* Sex
* Sex Group
* Trait Category
* Trait Value Type

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. Open up your browser and go to, http://dagris.local/
3. Log in as administrator, `user: admin` and `password: pass`.
4. Using the admin toolbar go to, `Structure > Taxonomy > Add Vocabulary`.
5. For each item listed below add a new vocabulary alone with the adjacent description:
    * **Breed Group**
      * Description: A group to which a breed belongs to.
    * **Breed Species**
      * Description: The species of a breed.
    * **Country**
      * Description: The country in which a breed is found or whose traits have been observed in.
    * **Document Type**
      * Description: The type of document studied.
    * **Management Condition**
      * Description: The management condition of a breed's trait.
    * **Region**
      * Description: The geographical region to which a country belongs to.
    * **Risk Status**
      * Description: The risk status of a breed in the country in which it is found in.
    * **Sex**
      * Description: Sex of a breed that exhibits a trait type.
    * **Sex Group**
      * Description: The sex groups related to a trait type.
    * **Trait Category**
      * Description: The category of a breed's trait.
    * **Trait Value Type**
      * Description: The value type of trait, quantitative, descriptive or both.

## Creating Taxonomy Terms Fields

To create the custom fields for a few of the vocabularies that require extra field, follow the instruction below

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. Issue the following commands to create the relevant fields:

**Breed Group**
```
  drush field-create breed_group field_ref_bg_species,entityreference,autocomplete
                                 field_bg_origin,text,textfield
                                 --entity_type=taxonomy_term
```
**Breed Species**
```
  drush field-create breed_species field_scientific_name,text,textfield
                                   --entity_type=taxonomy_term
```
**Country**
```
  drush field-create country field_ref_ct_region,entityreference,autocomplete
                             field_ct_code,text,textfield
                             field_ct_iso3_code,text,textfield
                             field_ct_iso_number,text,textfield
                             --entity_type=taxonomy_term
```
**Document Type**

Not needed

**Management Condition**

Not needed

**Region**
```
  drush field-create region field_ref_rg_parent,entityreference,autocomplete
                            --entity_type=taxonomy_term
```

**Risk Status**

Not needed

**Sex**
```
  drush field-create sex field_ref_sx_parent,entityreference,autocomplete
                         field_ref_sx_sex_group,entityreference,autocomplete
                         field_ref_sx_species,entityreference,autocomplete
                         field_sex_code,text,textfield
                         --entity_type=taxonomy_term
```

**Sex Group**

Not Needed

**Trait Category**

Not Needed

**Trait Value Type**

Not Needed

# Form Fields Enhancement

For both Content Types and Taxonomy Vocabularies, we need to tweak the fields for each form. There are two things we need to do; edit field labels and set referred entities.

## Field Labels

We need to edit the labels for each of the newly created fields of content types. To do that do the following: (e.g. breed content type)

1. Using the admin tool bar go to, `Structure > Content Types  > Breed > Manage fields`, there you will find every field listed.

  [![Breed Fields](images/breed_manage_fields.png)](images/breed_manage_fields.png)

2. Use edit link to access the edit form for each field. Change the label as appropriate and save the form.

Similarly for any taxonomy vocabulary follow these steps: (e.g. breed group)

1. Using the admin tool bar go to, `Structure > Taxonomy  > Breed Group > Manage fields`, there you will find every field listed.
2. Use edit link to access the edit form for each field. Change the label as appropriate and save the form.


## Entity References

Although we were able to create the field referencing different entities from one another, we haven't actually specified to which entit one reference.

For any entity, be it a content type or a taxonomy term, the steps to do this are the same:

1. Go to the fields management page of the entity.
2. Select a field with field type "Entity Reference".
3. In the "Entity Selection" section of the field settings form, select the Target Type, a target type could be of several types but we are only interested in two types:
  * Node: references a Drupal Content Type
  * Taxonomy Term: references a Drupal Taxonomy Term
4. Depending of the entity you want to reference pick one of the two choices from above.
5. From the Target bundles list, choose the exact name of the entity to reference.
6. From the sort by list, use any field you want to sort the list of entity references, normal to use either name or title in ascending order.
7. Save form to attach entity type.

After doing the above for each entity reference field we've created; we are ready to move on to our next task, [Data Migration](Data-Migration).

# Committing your work

As usual, once we complete a task we need to make sure we export our database and commit our changes to git.

1. Use the instructions in the Common Tasks page to [Export your database](Common-Tasks#export-drupal-database).
2. Add all changes to git: `git add .`.
3. Then we'll do our commit: `git commit -am "Created Content Creation Forms Closes #7"`
