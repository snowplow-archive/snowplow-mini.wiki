# Note - these instructions have been written for Snowplow-mini v2 (loading data into Redshift and validating that data is not supported in this v1)

## 4. Setup Redshift

Most Snowplow users will want to load their event-level data into Redshift. To do this, you'll need to:

1. Create a bucket on S3 for Snowplow-mini
2. Setup a Redshift cluster
3. Create a set of user credentials for Snowplow mini
4. Create the required Snowplow tables. Please ensure that all the tables are owned by the user created in step (3) e.g. `ALTER TABLE my_new_table OWNER TO my_new_user;`
5. Add the IP of Snowplow-mini to your Redshift whitelist
6. Enter the required details (AWS access key, secret key, redshift host, port, database name, username, password and schema name) via the setup bash script

Once you have setup Redshift, try sending some additional data to Snowplow-mini, and then inspect the data in Redshift. We recommend starting with the `atomic.events` table.
## 5. Setting up your own Iglu server

If you want to define your own events and entities, you'll need to setup [Iglu] [iglu server].

1. Create your Iglu server using [this setup script] [iglu-setup-script]
2. Add the two bucket names (one for the schemas and one for the jsonpaths 

We recommend creating a Github repo for your schemas to live on, based on [this example event dictionary] [example-event-dictionary]. To do that:

1. Create a new Github repo called e.g. `my-company-name-event-dictionary`
2. Copy [this subfolder][event-dictionary-subfolder] into the new repo
3. Follow the instructions in the [README] to create and publish your own schemas


[event-dictionary-subfolder]: https://github.com/snowplow/snowplow-mini/tree/master/resources/event-dictionary
[example-event-dictionary-readme]: https://github.com/snowplow/snowplow-mini/blob/master/resources/event-dictionary/README.md
[iglu]: https://github.com/snowplow/iglu
[iglu-setup-script]: