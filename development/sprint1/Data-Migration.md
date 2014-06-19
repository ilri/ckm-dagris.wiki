After creating the data entry forms, thereby setting up the database structure to hold our data, our next step is to migrate the data from the old database to our new Drupal application.

Unlike many other systems, Drupal has a very unique database that does not implement tried and tested database design principles such as [foreign keys](http://en.wikipedia.org/wiki/Foreign_key). In addition it does not define a single table to hold the information of a single entity, e.g. to hold a breed content type Drupal does not create a `Breeds` table but rather breaks up the entity into its fields and creates a database table for each of these fields while holding the part of the Breed information in the more generalized `node` table.

The above points make it extremely difficult if not impossible to just migrate data from the source database into Drupal's database. As it is the case with most features that we need; Drupal has a module to aid data migration, the [Migrate](https://drupal.org/project/migrate) module. To successfully migrate the data from the old system we need to three things:

* [Import the Microsoft SQL Server 2005 database for the old system, to MySQL](Data-Migration.md#convert-the-mssql-db-to-mysql-db)
* [Create a custom module that builds on the Migrate module to do actual migration from the new MySQL database to Drupal's database which also a MySQL Database](Data-Migration.md#creating-migrate-dagris-module)
* [Run the migration scripts created in our custom module to migrate the data](Data-Migration.md#run-the-migration)

## Convert the MSSQL DB to MySQL DB

Unfortunately, this requires a running MSSQL Server which can only run on a Windows Operating System. Therefore, temporarily we need to boot into a Windows Machine one that has both MSSQL and MySQL installed. The steps I have taken to do this are as follow:

2. Attached the old database to an MSSQL 2005 Server.
3. Opened an installed version of [MySQL Workbench](http://www.mysql.com/products/workbench/).
4. From the MySQL workbench, use the **Database Migration** shortcut link to start the migration wizard.
5. Click on the `Start Migration` button to start the migratoin process.
6. In the sourcr RDMS Connection Parameters fill in the following:
  * **Database System** - Microsoft SQL Server
  * **Stored Connection** - you can skip this one
  * **Connection Method** - ODBC (native)
  * **Driver** - SQL Server Native Client 11.0 (10.0 based on the MSSQL version that you have, to determine this please run the **odbcad32.exe** application from Windows Terminal).
  * **Server** - The name of your MSSQL instance
  * **Username** - Use the SQL authenticated user **sa**
  * **Password** - The password for you **sa** user.
  * **Database** - The name of the attached database, i.e. the old database
7. The next screen allows you to specify your target, in this case the MySQL database you want to move the data to. Very straight foward.
8. Continue with the on screen instruction until you get a positive confirmation from MySQL Workbench that your data has been successfuly migrate.

**Note** There are a number of detailed resource you can look into to see a step-by-step migration. To make things simpler, I've just added the links to these resouces so you can dig into them more by yourself.

  * [Official MySQL Data Migration Page](http://www.mysql.com/products/workbench/migrate/) - make sure you check out the Additional Resources at the bottom of the page as well.
  * [MySQL Workbench Blog Tutorial on Migration](http://mysqlworkbench.org/2012/07/migrating-from-ms-sql-server-to-mysql-using-workbench-migration-wizard/comment-page-1/) - this has been particularly useful.

Now that we've successfuly migrated our data to MySQL it now time to create a custom module that would allow us to move the data into Drupal.

## Creating Migrate DAGRIS module

To start off we need to install the migrate module first.

1. Go through the [Basic Steps](Support-for-Multiple-Sites-per-Country#basic-steps).
2. Use drush to download and install the migrate module, in terminal issue the command `drush en migrate`. This command will warn you that the module is not available but will also offer to download it and enable it for you.
3. Also make sure to enable the `migrate ui` module as well, issue the command `drush en migrate_ui`

Now that the `migrate` module with its Drupal User Interface has been installed, the next step is to build our custom module, `migrate_dagris`. Before we delve into the code, we need to understand what is happening in each `Migration` class.

In each class we are defining the following:
  * A source table with its fields
  * A destination Drupal entity
  * A mapping of the source table to the fields of the Drupal entity.
  * A class method `prepareRow` that is called before a row of the source table is mapped to an instance of the Drupal entity. This is included in the class to make sure that the only required field for the Drupal entity has atleast a temporary value. This is important because the `title` field (`name` field in case of taxonomy terms) is the field that is used in Drupal to display the entity.

Now we are ready to flesh out the custom module.

1. In the codebase, under `sites/all/modules`, create a directory called `migrate_dagris`
2. Go into the directory and create the following files:
  * *migrate_dagris.info* - default Drupal module information file. The contents of which are shown below (copy and paste):
    ```
    name = "Migrate DAGRIS"
    description = "Module to migrate DAGRIS data"
    package = "DAGRIS"

    dependencies[] = "migrate"

    files[] = "migrate_dagris.module"
    files[] = "migrate_dagris.migrate.inc"

    ;content type migrations

    files[] = "bibliography.inc"
    files[] = "breed.inc"
    files[] = "breed_country.inc"
    files[] = "breed_image.inc"
    files[] = "breed_web_link.inc"
    files[] = "contact.inc"
    files[] = "population.inc"
    files[] = "study_location.inc"
    files[] = "trait.inc"
    files[] = "trait_age.inc"
    files[] = "trait_identifier.inc"
    files[] = "trait_quantitative_value.inc"
    files[] = "trait_type.inc"

    ;Taxonomy Terms migrations

    files[] = "breed_group.inc"
    files[] = "country.inc"
    files[] = "document_type.inc"
    files[] = "management_condition.inc"
    files[] = "region.inc"
    files[] = "risk_status.inc"
    files[] = "sex_group.inc"
    files[] = "sex.inc"
    files[] = "species.inc"
    files[] = "trait_category.inc"
    files[] = "trait_value_type.inc"

    core = 7.x
    ```
  * *migrate_dagris.module* - another default Drupal module file, we will not have anything in there but it needs to be created.
  * *migrate_dagris.migrate.inc* - a `migrate` module required file that implements the `hook_migrate_api` function that is used to register the migration class that we are going to create.

    ```php
    /**
     * Implements hook_migrate_api().
     * Specifies we are using v2 of the migrate api
     *
     * @return int
     */
    function migrate_dagris_migrate_api() {
        $api = array(
            'api' => 2,
            'migrations' => array(
                'Bibliography' => array('class_name' => 'BibliographyMigration'),
                'Breed' => array('class_name' => 'BreedMigration' ),
                'BreedCountry' => array('class_name' => 'BreedCountryMigration'),
                'BreedImage' => array('class_name' => 'BreedImageMigration'),
                'BreedWebLink' => array('class_name' => 'BreedWebLinkMigration'),
                'Contact' => array('class_name' => 'ContactMigration'),
                'Population' => array('class_name' => 'PopulationMigration'),
                'StudyLocation' => array('class_name' => 'StudyLocationMigration'),
                'TraitAge' => array('class_name' => 'TraitAgeMigration'),
                'TraitIdentifier' => array('class_name' => 'TraitIdentifierMigration'),
                'TraitQuantitativeValue' => array('class_name' => 'TraitQuantitativeValueMigration'),
                'TraitType' => array('class_name' => 'TraitTypeMigration'),
                'Trait' => array('class_name' => 'TraitMigration'),
                'BreedGroup' => array('class_name' => 'BreedGroupMigration'),
                'Country' => array('class_name' => 'CountryMigration'),
                'DocumentType' => array('class_name' => 'DocumentTypeMigration'),
                'ManagementCondition' => array('class_name' => 'ManagementConditionMigration'),
                'Region' => array('class_name' => 'RegionMigration'),
                'RiskStatus' => array('class_name' => 'RiskStatusMigration'),
                'SexGroup' => array('class_name' => 'SexGroupMigration'),
                'Sex' => array('class_name' => 'SexMigration'),
                'Species' => array('class_name' => 'SpeciesMigration'),
                'TraitCategory' => array('class_name' => 'TraitCategoryMigration'),
                'TraitValueType' => array('class_name' => 'TraitValueTypeMigration'),
            ),
        );
        return $api;
    }
    ```
  * *bibliography.inc* - will hold code for the base dagris migration class `DagrisMigration` and the bibliography migration class, `BibliographyMigration`.
    ```php
    /**
     * Basic abstract intermediate class
     */
    abstract class DagrisMigration extends DynamicMigration {
        public $basicFormat;

        public function __construct() {
            // parent constructor is called first
            parent::__construct(MigrateGroup::getInstance('dagris'));

            // set migration team members for the UI
            $this->team = array(
                new MigrateTeamMember('Tsegaselassie Tadesse', 'tsegaselassi@gmail.com', t('DAGRIS consultant'))
            );

            //$this->issuePattern = 'http://drupal.org/node/:id:';
            Database::addConnectionInfo('dagris_migration', 'default', array(
                'driver' => 'mysql',
                'database' => 'dagris_migration',
                'username' => 'root',
                'password' => 'root',
                'host' => 'localhost',
                'prefix' => '',
            ));

        }

    }

    /**
     * The BibliographyMigration uses the mi_node_bibliograpies table as source and
     * creates Drupal nodes of type 'Bibliogrpahy' as destination.
     */
    class BibliographyMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Bibliography migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_bibliographies', 'bi')
                ->fields('bi', array(
                    'id',
                    'control',
                    'origin',
                    'database_mfn',
                    'sources',
                    'ilri_pub_category',
                    'bar_code_document_id',
                    'author',
                    'author_variant',
                    'first_author_address',
                    'corporate_author',
                    'title',
                    'subtitle',
                    'parallel_titles',
                    'title_in_english',
                    'author_source',
                    'corporate_source',
                    'title_source',
                    'series',
                    'series_title_other',
                    'volume_part_number',
                    'issn',
                    'languages_text',
                    'languages_summary',
                    'publisher',
                    'place',
                    'publication_year',
                    'physical_description',
                    'collation_notes',
                    'edition',
                    'isbn',
                    'conference_name',
                    'conference_place',
                    'conference_date',
                    'thesis',
                    'patent_country',
                    'subject_code',
                    'record_type_form_doc',
                    'descriptors',
                    'proposed_descriptors',
                    'cabi_descriptors',
                    'abstract',
                    'notes',
                    'url'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('bibliography');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'title');
            $this->addFieldMapping('field_control', 'control');
            $this->addFieldMapping('field_origin', 'origin');
            $this->addFieldMapping('field_database_mfn', 'database_mfn');
            $this->addFieldMapping('field_sources', 'sources');
            $this->addFieldMapping('field_ilri_pub_category', 'ilri_pub_category');
            $this->addFieldMapping('field_bar_code_document_id', 'bar_code_document_id');
            $this->addFieldMapping('field_author', 'author');
            $this->addFieldMapping('field_author_variant', 'author_variant');
            $this->addFieldMapping('field_first_author_address', 'first_author_address');
            $this->addFieldMapping('field_corporate_author', 'corporate_author');
            $this->addFieldMapping('field_subtitle', 'subtitle');
            $this->addFieldMapping('field_parallel_titles', 'parallel_titles');
            $this->addFieldMapping('field_title_in_english', 'title_in_english');
            $this->addFieldMapping('field_author_source', 'author_source');
            $this->addFieldMapping('field_corporate_source', 'corporate_source');
            $this->addFieldMapping('field_title_source', 'title_source');
            $this->addFieldMapping('field_series', 'series');
            $this->addFieldMapping('field_series_title_other', 'series_title_other');
            $this->addFieldMapping('field_volume_part_number', 'volume_part_number');
            $this->addFieldMapping('field_issn', 'issn');
            $this->addFieldMapping('field_languages_text', 'languages_text');
            $this->addFieldMapping('field_languages_summary', 'languages_summary');
            $this->addFieldMapping('field_publisher', 'publisher');
            $this->addFieldMapping('field_place', 'place');
            $this->addFieldMapping('field_publication_year', 'publication_year');
            $this->addFieldMapping('field_physical_description', 'physical_description');
            $this->addFieldMapping('field_collation_notes', 'collation_notes');
            $this->addFieldMapping('field_edition', 'edition');
            $this->addFieldMapping('field_isbn', 'isbn');
            $this->addFieldMapping('field_conference_name', 'conference_name');
            $this->addFieldMapping('field_conference_place', 'conference_place');
            $this->addFieldMapping('field_conference_date', 'conference_date');
            $this->addFieldMapping('field_thesis', 'thesis');
            $this->addFieldMapping('field_patent_country', 'patent_country');
            $this->addFieldMapping('field_subject_code', 'subject_code');
            $this->addFieldMapping('field_record_type_from_document', 'record_type_form_doc');
            $this->addFieldMapping('field_descriptors', 'descriptors');
            $this->addFieldMapping('field_proposed_descriptors', 'proposed_descriptors');
            $this->addFieldMapping('field_cabi_descriptors', 'cabi_descriptors');
            $this->addFieldMapping('field_abstract', 'abstract');
            $this->addFieldMapping('field_notes', 'notes');
            $this->addFieldMapping('field_url', 'url');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->title) > 255){
                $current_row->title = substr($current_row->title, 0, 255);
            }
            if(!$current_row->title){
                $current_row->title = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *breed.inc* - will hold code for the class, `BreedMigration`.
    ```php
    /**
     * The BreedMigration uses the mi_node_breeds table as source and
     * creates Drupal nodes of type 'Breed' as destination.
     */
    class BreedMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Breed migration');

            // add dependencies
            $this->dependencies = array('BreedGroup');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_breeds', 'br')
                ->fields('br', array(
                    'id',
                    'group_id',
                    'name_strain',
                    'name_synonym',
                    'subgroup_info',
                    'origin',
                    'habitat',
                    'main_location',
                    'special_characteristics'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('breed');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'name_strain');
            $this->addFieldMapping('field_ref_br_group', 'group_id')
                ->sourceMigration('BreedGroup');
            $this->addFieldMapping('field_synonyms', 'name_synonym');
            $this->addFieldMapping('field_subgroup', 'subgroup_info');
            $this->addFieldMapping('field_br_origin', 'origin');
            $this->addFieldMapping('field_br_habitat', 'habitat');
            $this->addFieldMapping('field_br_main_location', 'main_location');
            $this->addFieldMapping('field_special_characteristics', 'special_characteristics');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name_strain) > 255){
                $current_row->name_strain = substr($current_row->name_strain, 0, 255);
            }
            if(!$current_row->name_strain){
                $current_row->name_strain = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *breed_country.inc* - will hold code for the class, `BreedCountryMigration`.
    ```php
    /**
     * The BreedCountryMigration uses the mi_node_breed_countries table as source and
     * creates Drupal nodes of type 'BreedCountry' as destination.
     */
    class BreedCountryMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Breed Country migration');

            // add dependencies
            $this->dependencies = array('Breed', 'Country');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_breed_countries', 'bc')
                ->fields('bc', array(
                    'id',
                    'breed_id',
                    'country_id',
                    'local_name',
                    'present_use',
                    'main_location',
                    'risk_cause',
                    'habitat',
                    'rain_fall',
                    'temperature',
                    'relative_humidity',
                    'vegitation',
                    'altitude',
                    'latitude',
                    'longitude',
                    'comment',
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('breed_country');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'local_name');
            $this->addFieldMapping('field_ref_breed', 'breed_id')
                ->sourceMigration('Breed');
            $this->addFieldMapping('field_ref_bc_country', 'country_id')
                ->sourceMigration('Country');
            $this->addFieldMapping('field_present_use', 'present_use');
            $this->addFieldMapping('field_bc_main_location', 'main_location');
            $this->addFieldMapping('field_risk_cause', 'risk_cause');
            $this->addFieldMapping('field_habitat', 'habitat');
            $this->addFieldMapping('field_rainfall', 'rain_fall');
            $this->addFieldMapping('field_temperature', 'temperature');
            $this->addFieldMapping('field_relative_humidity', 'relative_humidity');
            $this->addFieldMapping('field_vegetation', 'vegitation');
            $this->addFieldMapping('field_altitude', 'altitude');
            $this->addFieldMapping('field_latitude', 'latitude');
            $this->addFieldMapping('field_longitude', 'longitude');
            $this->addFieldMapping('field_bc_comment', 'comment');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->local_name) > 255){
                $current_row->local_name = substr($current_row->local_name, 0, 255);
            }
            if(!$current_row->local_name){
                $current_row->local_name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *breed_group.inc* - will hold code for the class, `BreedGroupMigration`.
    ```php
    /**
     * The Breed GroupMigration uses the mi_term_breed_groups table as source and
     * creates Drupal nodes of type 'BreedGroup' as destination.
     */

    class BreedGroupMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Breed Group migration');

            // add dependencies
            $this->dependencies = array('Species');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'bg')
                ->fields('bg', array(
                    'id',
                    'species_id',
                    'name',
                    'origin'
                ))
                ->condition('category', 'breed_group');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('breed_group');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('field_ref_bg_species', 'species_id')
                 ->sourceMigration('Species');
            $this->addFieldMapping('field_bg_origin', 'origin');
        }
        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *breed_image.inc* - will hold code for the class, `BreedImageMigration`.
    ```php
    /**
     * The BreedImageMigration uses the mi_node_breeds table as source and
     * creates Drupal nodes of type 'BreedImage' as destination.
     */
    class BreedImageMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Breed Image migration');

            // add dependencies
            $this->dependencies = array('Breed');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_breed_images', 'bi')
                ->fields('bi', array(
                    'id',
                    'breed_id',
                    'caption',
                    'url',
                    'description',
                    'institution',
                    'copyright',
                    'date'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('breed_image');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'caption');
            $this->addFieldMapping('field_ref_img_breed', 'breed_id')
                ->sourceMigration('Breed');
            $this->addFieldMapping('field_img_url', 'url');
            $this->addFieldMapping('field_img_description', 'description');
            $this->addFieldMapping('field_img_institution', 'institution');
            $this->addFieldMapping('field_img_copyright', 'copyright');
            $this->addFieldMapping('field_img_date', 'date');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->caption) > 255){
                $current_row->caption = substr($current_row->caption, 0, 255);
            }
            if(!$current_row->caption){
                $current_row->caption = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *breed_web_link.inc* - will hold code for the class, `BreedWebLinkMigration`.
    ```php
    /**
     * The BreedWebLinkMigration uses the mi_node_breed_web_links table as source and
     * creates Drupal nodes of type 'BreedWebLink' as destination.
     */
    class BreedWebLinkMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Breed Web Link migration');

            // add dependencies
            $this->dependencies = array('Breed');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_breed_web_links', 'bwl')
                ->fields('bwl', array(
                    'id',
                    'breed_id',
                    'url',
                    'description',
                    'summary'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('breed_weblink');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'url');
            $this->addFieldMapping('field_ref_bw_breed', 'breed_id')
                ->sourceMigration('Breed');
            $this->addFieldMapping('field_bw_description', 'description');
            $this->addFieldMapping('field_bw_summary', 'summary');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->url) > 255){
                $current_row->url = substr($current_row->url, 0, 255);
            }
            if(!$current_row->url){
                $current_row->url = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *contact.inc* - will hold code for the class, `ContactMigration`.
    ```php
    /**
     * The ContactMigration uses the mi_node_breeds table as source and
     * creates Drupal nodes of type 'Contact' as destination.
     */
    class ContactMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Contact migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_contacts', 'ct')
                ->fields('ct', array(
                    'id',
                    'first_name',
                    'last_name',
                    'address',
                    'city',
                    'country',
                    'phone',
                    'fax',
                    'email'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('contact');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'first_name');
            $this->addFieldMapping('field_ref_ct_country', 'country'); // This should be an Entity Reference
            $this->addFieldMapping('field_ct_last_name', 'last_name');
            $this->addFieldMapping('field_ct_address', 'address');
            $this->addFieldMapping('field_ct_city', 'city');
            $this->addFieldMapping('field_ct_phone', 'phone');
            $this->addFieldMapping('field_ct_fax', 'fax');
            $this->addFieldMapping('field_ct_email', 'email');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->first_name) > 255){
                $current_row->first_name = substr($current_row->first_name, 0, 255);
            }
            if(!$current_row->first_name){
                $current_row->first_name = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *country.inc* - will hold code for the class, `CountryMigration`.
    ```php
    /**
     * The CountryMigration uses the mi_term_countries table as source and
     * creates Drupal nodes of type 'Country' as destination.
     */

    class CountryMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Country migration');

            // add dependencies
            $this->dependencies = array('Region');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'ct')
                ->fields('ct', array(
                    'id',
                    'region_id',
                    'name',
                    'code',
                    'iso3_code',
                    'iso_number'
                ))
                ->condition('category', 'country');

            // orderBy('style_parent', 'ASC'); for those with self relationships

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('country');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('field_ref_ct_region', 'region_id')
                ->sourceMigration('Region');
            $this->addFieldMapping('field_ct_code', 'code');
            $this->addFieldMapping('field_ct_iso3_code', 'iso3_code');
            $this->addFieldMapping('field_ct_iso_number', 'iso_number');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *document_type.inc* - will hold code for the class, `DocumentTypeMigration`.
    ```php
    /**
     * The Document Type Migration uses the mi_term_document_types table as source and
     * creates Drupal nodes of type 'DocumentType' as destination.
     */

    class DocumentTypeMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Document Type migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'dt')
                ->fields('dt', array(
                    'id',
                    'name',
                ))
                ->condition('category', 'document_type');

            // orderBy('style_parent', 'ASC'); for those with self relationships

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('document_type');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *management_condition.inc* - will hold code for the class, `ManagementConditionMigration`.
    ```php
    /**
     * The Document Type Migration uses the mi_term_document_types table as source and
     * creates Drupal nodes of type 'ManagementCondition' as destination.
     */

    class ManagementConditionMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Management Condition migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'mc')
                ->fields('mc', array(
                    'id',
                    'name',
                ))
                ->condition('category', 'management_condition');

            // orderBy('style_parent', 'ASC'); for those with self relationships

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('management_condition');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *population.inc* - will hold code for the class, `PopulationMigration`.
    ```php
    /**
     * The BreedMigration uses the mi_node_breeds table as source and
     * creates Drupal nodes of type 'Breed' as destination.
     */
    class PopulationMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Population migration');

            // add dependencies
            $this->dependencies = array('BreedCountry', 'Bibliography');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_populations', 'bp')
                ->fields('bp', array(
                    'id',
                    'breed_country_id',
                    'bibliography_id',
                    'size',
                    'census_year',
                    'report_year',
                    'female_number',
                    'male_number',
                    'PDAINo',
                    'female_trend',
                    'comment',
                    'published'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('breed_population');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'size');
            $this->addFieldMapping('field_ref_bp_breed_country', 'breed_country_id')
                ->sourceMigration('BreedCountry');
            $this->addFieldMapping('field_ref_bp_bibliography', 'bibliography_id')
                ->sourceMigration('Bibliography');
            $this->addFieldMapping('field_census_year', 'census_year');
            $this->addFieldMapping('field_report_year', 'report_year');
            $this->addFieldMapping('field_number_of_females', 'female_number');
            $this->addFieldMapping('field_number_of_males', 'male_number');
            $this->addFieldMapping('field_number_in_ai', 'PDAINo');
            $this->addFieldMapping('field_trend_of_females', 'female_trend');
            $this->addFieldMapping('field_bp_published', 'published');
            $this->addFieldMapping('field_bp_comment', 'comment');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->size) > 255){
                $current_row->size = substr($current_row->size, 0, 255);
            }
            if(!$current_row->size){
                $current_row->size = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *region.inc* - will hold code for the class, `RegionMigration`.
    ```php
    /**
     * The Region Migration uses the mi_term_regions table as source and
     * creates Drupal nodes of type 'Region' as destination.
     */

    class RegionMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Region migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'rg')
                ->fields('rg', array(
                    'id',
                    'parent_id',
                    'name',
                ))
                ->condition('category', 'region')
                ->orderBy('parent_id', 'ASC');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('region');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('field_ref_rg_parent', 'parent_id')
                ->sourceMigration($this->getMachineName());
            $this->addFieldMapping('name', 'name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *risk_status.inc* - will hold code for the class, `RiskStatusMigration`.
    ```php
    /**
     * The Risk Status Migration uses the mi_term_risk_statuses table as source and
     * creates Drupal nodes of type 'RiskStatus' as destination.
     */

    class RiskStatusMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Risk Status migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'rg')
                ->fields('rg', array(
                    'id',
                    'name',
                    'description',
                ))
                ->condition('category', 'risk_status');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('risk_status');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('description', 'description');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *sex.inc* - will hold code for the class, `SexMigration`.
    ```php
    /**
     * The Sex Migration uses the mi_term_Sexs table as source and
     * creates Drupal nodes of type 'Sex' as destination.
     */

    class SexMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Sex migration');

            // add dependencies
            $this->dependencies = array('Species', 'SexGroup');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'sx')
                ->fields('sx', array(
                    'id',
                    'parent_id',
                    'sex_group_id',
                    'species_id',
                    'name',
                    'description',
                ))
                ->condition('category', 'sex')
                ->orderBy('parent_id', 'ASC');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('sex');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('field_ref_sx_parent', 'parent_id')
                 ->sourceMigration($this->getMachineName());
            $this->addFieldMapping('field_ref_sx_sex_group', 'sex_group_id')
                 ->sourceMigration('SexGroup');
            $this->addFieldMapping('field_ref_sx_species', 'species_id');
            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('description', 'description');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *sex_group.inc* - will hold code for the class, `SexGroupMigration`
    ```php
    /**
     * The Sex Group Migration uses the mi_term_trait_type_sex table as source and
     * creates Drupal nodes of type 'SexGroup' as destination.
     */

    class SexGroupMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Sex Group migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'sg')
                ->fields('sg', array(
                    'id',
                    'name',
                ))
                ->condition('category', 'sex_group');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('sex_group');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *species.inc* - will hold code for the class, `SpeciesMigration`.
    ```php
    /**
     * The Species Migration uses the mi_term_species table as source and
     * creates Drupal nodes of type 'Species' as destination.
     */

    class SpeciesMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Species migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'sp')
                ->fields('sp', array(
                    'id',
                    'name',
                    'scientific_name',
                ))
                ->condition('category', 'species');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('breed_species');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('field_scientific_name', 'scientific_name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *study_location.inc* - will hold code for the class, `StudyLocationMigration`.
    ```php
    /**
     * The StudyLocationMigration uses the mi_node_StudyLocations table as source and
     * creates Drupal nodes of type 'StudyLocation' as destination.
     */
    class StudyLocationMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Study Location migration');

            // add dependencies
            $this->dependencies = array('Country', 'ManagementCondition');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_study_locations', 'sl')
                ->fields('sl', array(
                    'id',
                    'country_id',
                    'management_condition_id',
                    'code',
                    'name',
                    'longitude',
                    'latitude',
                    'altitude',
                    'temperature',
                    'rainfall',
                    'elivation',
                    'vegitation',
                    'soil_type',
                    'comment'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('study_location');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'name');
            $this->addFieldMapping('field_ref_sl_country', 'country_id')
                ->sourceMigration('Country');
            $this->addFieldMapping('field_ref_sl_mc', 'management_condition_id')
                ->sourceMigration('ManagementCondition');
            $this->addFieldMapping('field_sl_code', 'code');
            $this->addFieldMapping('field_sl_longitude', 'longitude');
            $this->addFieldMapping('field_sl_latitude', 'latitude');
            $this->addFieldMapping('field_sl_altitude', 'altitude');
            $this->addFieldMapping('field_sl_temperature', 'temperature');
            $this->addFieldMapping('field_sl_rainfall', 'rainfall');
            $this->addFieldMapping('field_sl_elevation', 'elivation');
            $this->addFieldMapping('field_sl_vegetation', 'vegitation');
            $this->addFieldMapping('field_sl_soil_type', 'soil_type');
            $this->addFieldMapping('field_sl_comment', 'comment');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *trait.inc* - will hold code for the class, `TraitMigration`.
    ```php
    /**
     * The TraitMigration uses the mi_node_traits table as source and
     * creates Drupal nodes of type 'Trait' as destination.
     */
    class TraitMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait migration');

            // add dependencies
            $this->dependencies = array('TraitType', 'BreedCountry', 'Bibliography', 'Sex', 'Contact' , 'ManagementCondition');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_traits', 'br')
                ->fields('br', array(
                    'id',
                    'breed_id',
                    'trait_type_id',
                    'breed_country_id',
                    'bibliography_id',
                    'sex_id',
                    'contact_id',
                    'management_condition_id',
                    'identifier_value',
                    'value',
                    'age',
                    'mean',
                    'standard_deviation',
                    'standard_error',
                    'size',
                    'comment',
                    'management',
                    'location',
                    'published'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('trait');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'identifier_value');
            $this->addFieldMapping('field_ref_tr_breed', 'breed_id')
                ->sourceMigration('Breed');
            $this->addFieldMapping('field_ref_tr_trait_type', 'trait_type_id')
                ->sourceMigration('TraitType');
            $this->addFieldMapping('field_ref_tr_breed_country', 'breed_country_id')
                ->sourceMigration('BreedCountry');
            $this->addFieldMapping('field_ref_tr_bibliography', 'bibliography_id')
                ->sourceMigration('Bibliography');
            $this->addFieldMapping('field_ref_tr_sex', 'sex_id')
                ->sourceMigration('Sex');
            $this->addFieldMapping('field_ref_tr_contact', 'contact_id')
                ->sourceMigration('Contact');
            $this->addFieldMapping('field_ref_tr_mc', 'management_condition_id')
                ->sourceMigration('ManagementCondition');
            $this->addFieldMapping('field_tr_value', 'value');
            $this->addFieldMapping('field_tr_age', 'age');
            $this->addFieldMapping('field_tr_mean', 'mean');
            $this->addFieldMapping('field_tr_standard_deviation', 'standard_deviation');
            $this->addFieldMapping('field_tr_standard_error', 'standard_error');
            $this->addFieldMapping('field_tr_size', 'size');
            $this->addFieldMapping('field_tr_comment', 'comment');
            $this->addFieldMapping('field_tr_management', 'management');
            $this->addFieldMapping('field_tr_location', 'location');
            $this->addFieldMapping('field_tr_published', 'published');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->identifier_value) > 255){
                $current_row->identifier_value = substr($current_row->identifier_value, 0, 255);
            }
            if(!$current_row->identifier_value){
                $current_row->identifier_value = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *trait_age.inc* - will hold code for the class, `TraitAgeLinkMigration`.
    ```php
    /**
     * The TraitAgeMigration uses the mi_node_trait_ages table as source and
     * creates Drupal nodes of type 'TraitAge' as destination.
     */
    class TraitAgeMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Age migration');

            // add dependencies
            $this->dependencies = array('Trait');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_trait_ages', 'ta')
                ->fields('ta', array(
                    'id',
                    'trait_id',
                    'value'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('trait_age');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'value');
            $this->addFieldMapping('field_ref_ta_trait', 'trait_id')
                ->sourceMigration('Trait');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->value) > 255){
                $current_row->value = substr($current_row->value, 0, 255);
            }
            if(!$current_row->value){
                $current_row->value = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *trait_category.inc* - will hold code for the class, `TraitCategoryMigration`.
    ```php
    /**
     * The Trait Category Migration uses the mi_term_trait_category table as source and
     * creates Drupal nodes of type 'TraitCategory' as destination.
     */

    class TraitCategoryMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Category migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'tc')
                ->fields('tc', array(
                    'id',
                    'name',
                ))
                ->condition('category', 'trait_category');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('trait_category');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```
  * *trait_identifier.inc* - will hold code for the class, `TraitIdentifierMigration`.
    ```php
    /**
     * The TraitIdentifierMigration uses the mi_node_trait_identifiers table as source and
     * creates Drupal nodes of type 'TraitIdentifier' as destination.
     */
    class TraitIdentifierMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Identifier migration');

            // add dependencies
            $this->dependencies = array('Trait');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_trait_identifiers', 'ti')
                ->fields('ti', array(
                    'id',
                    'trait_id',
                    'value'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('trait_identifier');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'value');
            $this->addFieldMapping('field_ref_ti_trait', 'trait_id')
                ->sourceMigration('Trait');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->value) > 255){
                $current_row->value = substr($current_row->value, 0, 255);
            }
            if(!$current_row->value){
                $current_row->value = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *trait_quantitative_value.inc* - will hold code for the class, `TraitQuantitativeValueMigration`.
    ```php
    /**
     * The TraitQuantitativeValueMigration uses the mi_node_trait_quantitative_values table as source and
     * creates Drupal nodes of type 'TraitQuantitativeValue' as destination.
     */
    class TraitQuantitativeValueMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Quantitative Value migration');

            // add dependencies
            $this->dependencies = array('Trait');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_trait_quantitative_values', 'tqv')
                ->fields('tqv', array(
                    'id',
                    'trait_id',
                    'mean',
                    'standard_deviation',
                    'standard_error',
                    'size'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('trait_quantitative_value');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'size');
            $this->addFieldMapping('field_ref_tqv_trait', 'trait_id')
                ->sourceMigration('Trait');
            $this->addFieldMapping('field_tqv_mean', 'mean');
            $this->addFieldMapping('field_tqv_sd', 'standard_deviation');
            $this->addFieldMapping('field_tqv_se', 'standard_error');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->size) > 255){
                $current_row->size = substr($current_row->size, 0, 255);
            }
            if(!$current_row->size){
                $current_row->size = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *trait_type.inc* - will hold code for the class, `TraitTypeMigration`.
    ```php
    /**
     * The TraitTypeMigration uses the mi_node_trait_types table as source and
     * creates Drupal nodes of type 'TraitType' as destination.
     */
    class TraitTypeMigration extends DagrisMigration {

        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Type migration');

            // add dependencies
            $this->dependencies = array('TraitCategory', 'SexGroup', 'TraitValueType');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_node_trait_types', 'tt')
                ->fields('tt', array(
                    'id',
                    'trait_category_id',
                    'sex_group_id',
                    'trait_value_type_id',
                    'name',
                    'description',
                    'identifier_required',
                    'identifier_name',
                    'identify_what',
                    'age_required',
                    'use_in_summary'
                ));

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationNode('trait_type');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE
                    )
                ), MigrateDestinationNode::getKeySchema()
            );
            $this->addFieldMapping('title', 'name');
            $this->addFieldMapping('field_ref_tt_trait_category', 'trait_category_id')
                ->sourceMigration('TraitCategory');
            $this->addFieldMapping('field_ref_tt_sex_group', 'sex_group_id')
                ->sourceMigration('SexGroup');
            $this->addFieldMapping('field_ref_tt_trait_value_type', 'trait_value_type_id')
                ->sourceMigration('TraitValueType');
            $this->addFieldMapping('field_tt_description', 'description');
            $this->addFieldMapping('field_tt_identifier_required', 'identifier_required');
            $this->addFieldMapping('field_tt_identifier_name', 'identifier_name');
            $this->addFieldMapping('field_tt_identify_what', 'identify_what');
            $this->addFieldMapping('field_tt_age_required', 'age_required');
            $this->addFieldMapping('field_tt_use_in_summary', 'use_in_summary');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }

    }
    ```
  * *trait_value_type.inc* - will hold code for the class, `TraitValueTypeMigration`
    ```php
     /**
     * The Trait Value Type Migration uses the mi_taxonomy table as source and
     * creates Drupal nodes of type 'TraitValueType' as destination.
     */

    class TraitValueTypeMigration extends DagrisMigration {
        public function __construct() {
            // call parent constructor
            parent::__construct();

            // add a description
            $this->description = t('Trait Value Type migration');

            // define query
            $query = Database::getConnection('default', 'dagris_migration')
                ->select('mi_taxonomy', 'tvt')
                ->fields('tvt', array(
                    'id',
                    'name',
                    'code',
                    'description'
                ))
                ->condition('category', 'trait_value_type');

            $this->source = new MigrateSourceSQL($query);
            $this->destination = new MigrateDestinationTerm('trait_value_type');
            $this->map = new MigrateSQLMap($this->machineName, array(
                    'id' => array(
                        'type' => 'int',
                        'unsigned' => TRUE,
                        'not null' => TRUE,
                    )
                ), MigrateDestinationTerm::getKeySchema()
            );

            $this->addFieldMapping('name', 'name');
            $this->addFieldMapping('description', 'description');
            $this->addFieldMapping('field_tvt_code', 'code');
        }

        /**
         * Make sure there is value for the title destination field
         * and that the length of the string does not exceed 255
         * @param  [array] $current_row [The current row to be commited into the drupal database]
         * @return [boolean]              [Response to either to continue with adding the row or not]
         */
        public function prepareRow($current_row) {
            if(strlen($current_row->name) > 255){
                $current_row->name = substr($current_row->name, 0, 255);
            }
            if(!$current_row->name){
                $current_row->name = "Unspecified-" . time();
            }
            return TRUE;
        }
    }
    ```

  **Note** If you are copying and pasting the code above, make use you have an opening PHP tag, `<?php`, in the beginning of each file except for the `migrate_dagris.info` file.

After creating the directory structre and the files with their contents, it's important to let Drupal pick up these changes by clear the Drupal Cache. To do this run in the terminal from within the project directory the following drush command, `drush cc all`.

## View the Migration Status

Once we have our migration files in place we can see the migration status. The status indicates if:
  * we have run migration previously
  * every migration finished without error or not
  * shows the errors encountered if any and some other useful things.

We can view the status of our migration either through `drush` or the `migration ui` in Drupal.

To view the status in the terminal:

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. Run the following command, `drush migration-status` or `drush ms` for short.

  ![Drush Migration Status](images/drush_migration_status_view.png)

To view the migration status in Drupal:

1. Open the DAGRIS Drupal project in your browser.
2. Using the admin toolbar, go to `Content > Migrate`.

  ![Migrate UI Status](images/migrate_ui_status.png)

Using the Drupal interface you can get more detail about each migration class by clicking on the name of the migration. This is very helpful in making sure the relevant fields are mapped from the source to the Drupal entity.

## Run the Migration

Now the only thing left to do is run the migration, to actually move the data to our Drupal database.

1. Go through the [Basic Steps](Common-Tasks#basic-steps).
2. In the terminal issue the following command, `drush mi --all`.

**Note** Because of the number of records that are to be migrated this command will run for a long time, be patient and wait for it to finish.

Once the migration finishes, make sure everything has been migrated by verifying that there are not error messages in the `migate ui`.

## Commit your work

As usual, once we complete a task (several tasks in this case) we need to make sure we export our database and commit our changes to git.

1. Use the instructions in the Common Tasks page to [Export your database](Common-Tasks#export-drupal-database).
2. Add all changes to git: `git add .`.
3. Then we'll do our commit: `git commit -am "Imported data to MySQL, Created custom migration module and migrated data into Drupal Closes #13 Closes #15 Closes #16 and Closes #12"`
