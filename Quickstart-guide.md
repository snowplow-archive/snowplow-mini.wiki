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
elastic-container-dns.amazonaws.com
```

An easy way to quickly send a few test events is to use our example web page.

1. Download the [example web page][example-web-page] locally
2. Update the both places in the example web page where it says `{{ insert collector URL here }}` argument to the collector URL. This is the same as the public DNS for Snowplow-mini, but you need to add `:8080` onto the end of it. (The port that the Snowplow-mini collector can be found on.)
3. Load the html file in your browser and click some buttons to send some events!
4. Click on the buttons / link to trigger different events

## 3. View the data in Kibana

Data sent to Snowplow-mini will be processed and loaded into Kibana in real-time.

To view the data in Kibana, navigate in your browser to the public DNS for Snowplow-mini and add port 5601 e.g. `elastic-container-dns.amazonaws.com:5601`

Once you've loaded Kibana you should be able to view the data via the discover interface:

![kibana-discover-ui][kibana-discover-pic1]

This is the Kibana Discover UI. You can view the number of events recorded over time on the histogram at the top. By selecting one of the bars you can zoom into just those events:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic2]

You can then inspect the individual event data in the UI below:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic3]

## 4. Next steps

### 4.1 Try sending events from other places

Now you can instrument any other Snowplow tracker - just make sure to set the collector URL to your Snowplow-mini public DNS with the 8080 port explicitly specified (`:8080`).

### 4.2 Setup Snowplow proper...

...and start recording events at scale.





[snowplow-mini-bintray-link]: 
[example-web-page]: https://github.com/snowplow/snowplow-mini/blob/master/examples/example-web-page-1.html
[kibana-discover-pic1]: img/quickstart-view-data-in-kibana.png
[kibana-discover-pic2]: img/quickstart-view-data-in-kibana-2.png
[kibana-discover-pic3]: img/quickstart-view-data-in-kibana-3.png