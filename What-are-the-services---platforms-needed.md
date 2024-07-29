### Heroku
Heroku is the main hosting platform for Complaint Manager and provides several additional features beyond hosting the app

### Postgres
The Heroku Postgres addon provides a database for the app

### Papertrail
The Heroku Papertrail addon captures logs from Complaint Manager. If you click on Papertrail on your Heroku account, you can see log messages in real time

### AWS
API Gateway
Provides routing for service calls (this has never needed maintenance, so hopefully it remains dependable and invisible)

### S3
S3 provides document storage. All letters that are created are stored there, also any files attached to cases are stored there. If you navigate to S3 in AWS, you can find all the files that are stored for your app.

### ElasticSearch
Elastic search provides search functionality, allowing you to search by the various fields for specific cases. The Elastic search index is updated automatically from the app. If for some reason you no longer need the search capability, you could cancel the elastic account and turn off the searchCasesFeature feature flag (see [this page on how to change feature flags](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/altering-features)) and the search bar will disappear, but you would probably need technical help if you ever wanted to get that search functionality back

### Google APIs
We use Google APIs to validate and autocomplete addresses for civilians and for incident locations. If you don't want address validation anymore you can cancel your Google APIs subscription and turn off the googleAddressAPI feature flag (see [this page on how to change feature flags](https://sites.google.com/thoughtworks.com/tw-invisible-institute-wiki/admin-how-to-guides/altering-features))