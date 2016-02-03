# Getting started with snowplow mini

## 1. Install Snowplow-mini

Snowplow-mini is available as a docker image. The simplest way to run it is via the EC2-container service.

To do that:

1. Grab the image from bintray (link [here][snowplow-mini-bintray-link])
2. Upload to EC2 Container Service
3. Grab the public DNS from the EC2 Container Service

## 2. Send some events to Snowplow-mini

Now that Snowplow-mini is up and running, you can ping some events at it!

First, we need to grab the public DNS for snowplow-mini. This can be fetched directly from the EC2 container service UI.

In the UI, select the application:

And scroll down to view the public DNS:



The collector URL is the public DNS with the port specified e.g.

```
elastic-container-dns.amazonaws.com:8080
```

An easy way to quickly send a few test events is to use our example web page.

1. Download the example web page locally
2. Update the both places in the example web page where it says `{{ insert collector URL here }}` argument to the collector URL identified above
3. Load the html file in your browser and click some buttons to send some events!
4. In a separate tab navigate to Kibana - this can be found on  navigate to Kibana to view the data landing in Snowplow

## 3. View the data in Kibana

Data sent to Snowplow-mini will be processed and loaded into Kibana in real-time.

To view the data in Kibana, navigate in your browser to the public DNS for Snowplow-mini and add port 5601:



## 4. Setting up Redshift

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




[snowplow-mini-bintray-link]: 
[event-dictionary-subfolder]: https://github.com/snowplow/snowplow-mini/tree/master/resources/event-dictionary
[example-event-dictionary-readme]: https://github.com/snowplow/snowplow-mini/blob/master/resources/event-dictionary/README.md
[iglu]: https://github.com/snowplow/iglu
[iglu-setup-script]: