# Getting started with snowplow mini

# Deploy SnowplowMini onto an EC2 instance

Snowplow-Mini is available as an AMI in the following regions:

- us-east-1,
- us-west-2,
- us-west-1,
- eu-central-1,
- eu-west-1,
- ap-southeast-1,
- ap-northeast-1,
- ap-southeast-2,
- sa-east-1

## 1. Create a Security Group

In the EC2 Console UI select `Security Groups` from the panel on the left.

Select the `Create Security Group` button and fill in the name, description and what VPC you want to attach it to.

You will then need to add the following InBound rules with either `0.0.0./0` as the source or something more restrictive:

* Scala Stream Collector: `Custom TCP Rule | Port Range (8080)`
* Elasticsearch: `Custom TCP Rule | Port Range (9200)`
* Kibana UI: `Custom TCP Rule | Port Range (5601)`

You should also add an `SSH` rule to allow you to get onto the box for debugging purposes.

For OutBound you can leave the default to allow everything out.

## 2. Launch the instance

In the EC2 Console UI select the `Launch Instance` button then select the `Community AMIs` button.

### 2.1 Choose AMI

In the search bar enter `snowplow-mini-0.1.0` to find the needed AMI then select it.

### 2.2 Choose an Instance Type

As we are going to be running several applications in unison we recommend to use `t2.medium` or larger.

### 2.3 Configure Instance

If you created your Security Group in a different VPC than the default you will need to select the same VPC in the Network field.

Next open the `Advanced Details` section and paste in [this user-data script](https://raw.githubusercontent.com/snowplow/snowplow-mini/master/scripts/2_run_packer.sh).

### 2.4 Add Storage

Depending on how long you intend to run SnowplowMini and how much data you intend to send you will need to change the size of the block store accordingly.  For basic testing and debugging 8gb should suffice.

We also recommend changing the `Volume Type` to GP2 from Magnetic for a smoother experience with Elasticsearch.

### 2.5 Tag Instance

Add any tags you like here.

### 2.6 Configure Security Group

Select the Security Group you created in Step 1.

### 2.7 Review

Press the `Launch` button and select an existing key-pair if you want to be able to SSH onto the box.

## 3. Testing

To check that SnowplowMini is running properly:

* Get the instances Public IP and check the health status of the collector like so:
  - `curl http://< the public ip>:8080/health`
  - You should see a `200 OK` response

* Open up Elasticsearch and check the returned JSON:
  - `curl http://< the public ip>:9200`
  - You should see a `200 OK` response

## 4. Send some events to Snowplow-mini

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

## 5. View the data in Kibana

Data sent to Snowplow-mini will be processed and loaded into Kibana in real-time.

To view the data in Kibana, navigate in your browser to the public DNS for Snowplow-mini and add port 5601 e.g. `elastic-container-dns.amazonaws.com:5601`

Once you've loaded Kibana you should be able to view the data via the discover interface:

![kibana-discover-ui][kibana-discover-pic1]

This is the Kibana Discover UI. You can view the number of events recorded over time on the histogram at the top. By selecting one of the bars you can zoom into just those events:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic2]

You can then inspect the individual event data in the UI below:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic3]

## 6. Next steps

### 6.1 Try sending events from other places

Now you can instrument any other Snowplow tracker - just make sure to set the collector URL to your Snowplow-mini public DNS with the 8080 port explicitly specified (`:8080`).

### 6.2 Setup Snowplow proper...

...and start recording events at scale.

[snowplow-mini-bintray-link]: 
[example-web-page]: https://github.com/snowplow/snowplow-mini/blob/master/examples/example-web-page-1.html
[kibana-discover-pic1]: img/quickstart-view-data-in-kibana.png
[kibana-discover-pic2]: img/quickstart-view-data-in-kibana-2.png
[kibana-discover-pic3]: img/quickstart-view-data-in-kibana-3.png
