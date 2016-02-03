# Getting started with snowplow mini

## 1. Install snowplow-mini

Snowplow-mini is available as a docker image. The simplest way to run it is via the EC2-container service.
To do that:

1. Grab the image from bintray
2. Upload to EC2 Container Service
3. Grab the public DNS from the EC2 Container Service

## 2. Send some events to Snowplow-mini

Now that snowplow-mini is up and running, you can ping some events at it!

The collector URL is the public DNS with the port specified e.g.

```
elastic-container-dns.amazonaws.com:8080
```

An easy way to quickly send a few test events is to use our example web page.

1. Download the example web page locally
2. Update the `setCollectorUrl` argument to the collector URL identified above
3. Load the html file in your browser and click some buttons to send some events
4. In a separate tab, navigate to Kibana to view the data landing in Snowplow

