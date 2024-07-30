# How do I update the roster of police officers / people in custody?

1. Connect with the database:
  * First download an app called [DBeaver](https://dbeaver.io/) (there are many apps that will let you manipulate a database so if you're already comfortable with one feel free to use that, but the following instructions will be DBeaver specific)
  * Add a connection to your database (see [this other wiki page](https://github.com/PublicDataWorks/complaint-manager/wiki/Altering-features#how-do-i-change-these-features))
    * Find the Credentials from [data.heroku.com](https://data.heroku.com/) (login with your Heroku credentials)
    * Click on the database (there should be only one)
    * Go to the "Credentials" tab to see the credentials
    * Add the connection
      * Open DBeaver
      * Click the "Add Connection" button
        * Choose PostgreSQL (should have an elephant icon)
        * Fill out the Host, Database, Username, and Password fields
        * Click "Test Connection" and if that succeeds click "Finish"
2. Download the current roster and store it 
  * On the left sidebar expand the database, open the databases folder, and right click on inmates  for the in custody roster (HCSOC) OR right click on officers for the police officers roster (NOIPM). 
  * Select export data from the menu
  * Click on next until the button is greyed out and then select proceed
  * Take a look at the csv file exported and store it somewhere safe 
3. Upload a new roster
  * Make a copy of the csv file stored on step 2
  * Make the changes needed on this file, updating only the rows on the file and not changing any of the columns
  * Save this file with a different name than the backup one retrieved on step2
  * Go to the database again, select the officers or the inmates table
  * Right click on the table name and select "import data" 
  * Select the input file with the name of the new file created for the updated roster
  * Proceed with the import by clicking on "next" and then "proceed"
  * You may see errors on this stage. Make sure to correct the errors indicated and then repeat the import process.

# How Do I Generate a Compliant CSV with the Current Data?
Use these Heroku dataclips to get a CSV file:
* [noipm-staging](https://data.heroku.com/dataclips/udoheddhlpezcenohsoyypgcvlro) (NOT PRODUCTION DATA)
* [hcsoc-staging](https://data.heroku.com/dataclips/novfaknlvpuafkvsxwxbihvmyhgv) (NOT PRODUCTION DATA)
* [noipm-production](https://data.heroku.com/dataclips/vazelrgetvkpampsgrvgrtuzrpzt)
* [hcsoc-production](https://data.heroku.com/dataclips/pnjldljslhreectkfzcljnqhuyjz)