<a name="top" />

# Getting started with Snowplow Mini

This page refers to version 0.3.0 of Snowplow Mini.

## Contents

- 1. [Overview](#overview)
- 2. [Setup](#setup)
  - 2.1 [Security Group](#security-group)
  - 2.2 [Launch the server](#launch-the-server)
  - 2.3 [Testing](#testing)
  - 2.4 [Iglu Server usage](#iglu-server-usage)
  - 2.5 [Custom enrichments](#custom-enrichments)
- 3. [Send some events](#send-some-events)
- 4. [View data in Kibana](#view-in-kibana)
- 5. [Next steps](#next-steps)

<a name="overview" />

## 1. Overview

Snowplow Mini is, in essence, the Snowplow real time stack inside of a single image. It is an easily-deployable, single instance version of Snowplow that serves three use cases:

1. Giving a Snowplow consumer (e.g. an analyst / data team / marketing team) a way to quickly understand what Snowplow "does" i.e. what you put it at one end and take out of the other
2. Giving developers new to Snowplow an easy way to start with Snowplow and understand how the different pieces fit together
3. Giving people running Snowplow a quick way to debug tracker updates (because they can)

This service is available as an EC2 image within the AWS Community AMIs in the following regions:

- ap-northeast-1: ami-212cd447
- ap-northeast-2: ami-054a926b
- ap-south-1: ami-52490d3d
- ap-southeast-1: ami-fb5b3998
- ap-southeast-2: ami-90b055f2
- ca-central-1: ami-6b44fa0f
- eu-central-1: ami-cf11bba0
- eu-west-1: ami-9b6398e2
- eu-west-2: ami-19c6d67d
- sa-east-1: ami-b56615d9
- us-east-1: ami-3e707945
- us-east-2: ami-cbdffcae
- us-west-1: ami-a6390dc6
- us-west-2: ami-e3ad479b

The software stack installed:

* Snowplow Stream Collector 0.9.0
* Snowplow Stream Enrich 0.10.0
* Snowplow Elasticsearch Sink 0.8.0
* Snowplow Iglu Server 0.2.0
* Elasticsearch 1.7.5
* Kibana 4.0.1
* Postgresql 9.5

Note: All services are configured to start automatically so everything should happily survive restarts/shutdowns.

[Back to top](#top)

<a name="setup" />

## 2. Setup

All setup for Snowplow Mini is done within the AWS Console and will incur small amounts of running costs, depending on the size of the EC2 instance you select.

[Back to top](#top)

<a name="security-group" />

### 2.1 Security Group

In the EC2 Console UI select `Security Groups` from the panel on the left.

Select the `Create Security Group` button and fill in the name, description and what VPC you want to attach it to.

You will then need to add the following InBound rules:

![snowplow-mini-security-group][security-group-setup]
  - Custom TCP Rule | Port Range (80) 
  - CIDR range `0.0.0.0/0`
  - Custom TCP Rule | Port Range (443) 
  - CIDR range `0.0.0.0/0` 
* SSH (optional): 
  - Custom TCP Rule | Port Range (22)
  - CIDR range `{{ YOUR IP HERE }}/32`

For OutBound you can leave the default to allow everything out.

[Back to top](#top)

<a name="launch-the-server" />

### 2.2 Launch the server

In the EC2 Console UI select the `Launch Instance` button then select the `Community AMIs` button.

#### 2.2.1 Choose AMI

In the search bar enter `snowplow-mini-0.3.0` to find the needed AMI and then select it.

#### 2.2.2 Choose an Instance Type

As we are going to be running several applications in unison we recommend to use a `t2.medium` or larger.

#### 2.2.3 Configure Instance

If you created your Security Group in a different VPC than the default you will need to select the same VPC in the Network field.

__NOTE__: If you select a custom VPC ensure that you select `Enable` for the Auto-assign Public IP option.

Next,

1. open the `Advanced Details` section 
2. paste in [this user-data script](https://raw.githubusercontent.com/snowplow/snowplow-mini/master/utils/scripts/user_data.sh), and
3. update the UID value `980ae3ab-3aba-4ffe-a3c2-3b2e24e2ffce` with a random UUID that you've generated, e.g. by running `uuidgen` at the command line, or an online UUID generator like [this one](https://www.uuidgenerator.net/). Make a note of this UUID - it is the Super API key for the Iglu schema registry that is bundled with Snowplow Mini: you'll need it to upload your own event and context schemas to Snowplow Mini.

__NOTE__: When using this API Key after setup it must be converted to all lower case.

4. If you want to use HTTPS connection with Snowplow Mini, you need to make tls=on and change example.com with your domain name in the user_data.sh script. Make sure that domain name which you will submit with user_data.sh is redirected to the ip of the server which Snowplow Mini will run. If you do not want to use HTTPS connection, you need to make tls=off and remain domain name unchanged in the user_data.sh script.

__NOTE__: If you select the tls on and submit domain name, you should reboot the instance right after initialization of the instance. Make sure that domain name registered to ip of the instance. You can check whether domain name binds to correct ip with [nslookup command][nslookup-stackoverflow].

5. While accessing Snowplow Mini services, http authentication is required. Change username and password fields in the user_data.sh for http authentication. Make a note of this username and password, you'll need them to access Snowplow Mini services. 


Your screen should look like this:

![configure-snowplow-mini-ec2-instance][configure-instance]

#### 2.2.4 Add Storage

Depending on how long you intend to run Snowplow Mini and how much data you intend to send/store you will need to change the size of the block store accordingly.  For basic testing and debugging 8gb should suffice.

We also recommend changing the `Volume Type` to GP2 from Magnetic for a smoother experience.

#### 2.2.5 Tag Instance

Add any tags you like here.

#### 2.2.6 Configure Security Group

Select the Security Group you created in Step 2.1.

#### 2.2.7 Review

Press the `Launch` button and select an existing key-pair, or create a new one, if you want to be able to SSH onto the box.

[Back to top](#top)

<a name="testing" />

### 2.3 Testing

Once Snowplow Mini has finished initializing you can check that Snowplow Mini is running properly:

* Get the instances Public IP and check the health status of the collector like so:
  - `curl http://< the public ip>/health`
  - You should see a `200 OK` response

* Open up Elasticsearch and check the returned JSON:
  - `curl --user username:password http://< the public ip>/elasticsearch`
  - You should see a `200 OK` response

* Open up the Iglu Server frontend:
  - In your browser navigate to: `http://< the public ip>/iglu-server`
  - Enter your API key from step 2.2.3 in the top right
  - Attempt to create a new `api_key` in the keygen section

* Send some events though the pipeline:
  - Do: `curl http://< the public ip>/i?e=pv`
  - Then run: `curl --user username:password http://<public ip>/elasticsearch/good/good/_count`
    - You should see a count of 1.

To understand the flow of data please refer to the following diagram:

![snowplow-mini-topology][snowplow-mini-topology]

[Back to top](#top)

<a name="iglu-server-usage" />

### 2.4 Iglu Server usage

To test and send non-standard Snowplow events such as your own custom-contexts and unstructured events you will need to load them into the Iglu Server.

1. Get a local copy of your Iglu repository which contains your schemas.
  - This should be modelled after [this folder](https://github.com/snowplow/iglu-central/tree/master/schemas)
2. Download the latest Igluctl from Bintray: 
```bash
$host wget http://dl.bintray.com/snowplow/snowplow-generic/igluctl_0.2.0.zip
$host unzip -j igluctl_0.2.0.zip
```
3. Run the executable with the following input:
  - The Host address of the Iglu Server: `http://< the public ip>/iglu-server`
  - The Super API Key you created in step 2.2.3
  - The path to your schemas
For example to load the `iglu-central` repository into the Iglu Server:

```bash
$host /path/to/igluctl static push iglu-central/schemas http://< the public ip>/iglu-server 980ae3ab-3aba-4ffe-a3c2-3b2e24e2ffce --public
```

Note: this example assumes the `iglu-central` repository has been cloned in the same directory as the where executable is ran.

4. After uploading the schemas don't forget the clear the cache with restart button under the control plane tab in the Snowplow Mini dashboard.

[Back to top](#top)
<a name="custom-enrichments" />

### 2.5 Custom enrichments

To add enrichments to Snowplow Mini:

1. SSH into the Snowplow mini machine: `ssh -i private-key.pem ubuntu@IP`
2. Create a directory to store enrichments: `mkdir snowplow/configs/enrichments`
3. Copy or create a new file containing the enrichment. The enrichment should follow the format [here](https://github.com/snowplow/snowplow/wiki/Configurable-enrichments). If the enrichment relies on additional schemas these should be uploaded to the Iglu server using the API: `vim snowplow/configs/enrichments/example.json`
4. Add the --enrichments folder to the init.d file for stream enrich: `sudo vim /etc/init.d/snowplow_stream_enrich_0.7.0`
5. Add `--enrichments file:/home/ubuntu/snowplow/configs/enrichments` to the end of the cmd= string.
6. Save the file
7. Restart the stream service: `sudo service snowplow_stream_enrich_0.7.0 restart`

[Back to top](#top)
<a name="send-some-events" />

## 3. Send some events to Snowplow Mini

Now that Snowplow Mini is up and running, you can ping some events at it!  An easy way to quickly send a few test events is to use our example web page.

1. Open up the Snowplow Mini UI at: `http://< the public ip>/home`
2. Login with username and password which you choose in step 2.2.3
2. Select the `Example Events` Tab
3. Press the event triggering buttons on the page!

[Back to top](#top)

<a name="view-in-kibana" />

## 4. View the data in Kibana

Data sent to Snowplow Mini will be processed and loaded into Kibana in real time.

To view the data in Kibana, navigate in your browser to the `http://< the public ip>/kibana`

### 4.1 Set up the index patterns

To get at the data you will first need to configure your index patterns within Kibana.  Snowplow Mini comes with two:

* `good` : For all of your good events.
* `bad` : For all of your bad events.

On the Settings tab type these index names into the `Index name or pattern` field.  For `good` select the `collector_tstamp` Time-field name.  For `bad` select the `failure_tstamp` Time-field name.

That's all there is to it!

### 4.2 Discover your data

Once you've loaded Kibana you should be able to view the data via the discover interface:

![kibana-discover-ui][kibana-discover-pic1]

This is the Kibana Discover UI. You can view the number of events recorded over time on the histogram at the top. By selecting one of the bars you can zoom into just those events:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic2]

You can then inspect the individual event data in the UI below:

![kibana-discover-ui-zoom-in-on-bar][kibana-discover-pic3]

[Back to top](#top)

<a name="next-steps" />

## 5. Next steps

### 5.1 Try sending events from other places

Now you can instrument any other Snowplow tracker - just make sure to set the collector URL to `http://< the public ip>`

#### Allow the use of a third-party cookie.

See [the documentation](https://github.com/snowplow/snowplow/wiki/Scala-Stream-Collector#user-identification) of the Scala Stream Collector for more information regarding the third-party cookie and the `network_userid`

By default the cookie is enable. In order to enable it you can simply edit [this part](https://github.com/snowplow/snowplow-mini/blob/master/resources/configs/snowplow-stream-collector.hocon#L37-L48) of the config file.
You can find the exact location of the config file in [this line](https://github.com/snowplow/snowplow-mini/blob/master/resources/init/snowplow_stream_collector_0.6.0#L13). 


### 5.2 Setup Snowplow proper...

...and start recording events at scale.

[Back to top](#top)

[example-web-page]: https://github.com/snowplow/snowplow-mini/blob/master/examples/example-web-page-1.html
[snowplow-mini-topology]: https://raw.githubusercontent.com/snowplow/snowplow-mini/master/utils/topology/snowplow-mini-topology.jpg
[kibana-discover-pic1]: img-v0.3.0/quickstart-view-data-in-kibana-1.png
[kibana-discover-pic2]: img-v0.3.0/quickstart-view-data-in-kibana-2.png
[kibana-discover-pic3]: img-v0.3.0/quickstart-view-data-in-kibana-3.png
[security-group-setup]: img-v0.3.0/security-groups-setup.png
[configure-instance]:   img-v0.3.0/configure-instance.png
[nslookup-stackoverflow]: https://stackoverflow.com/a/3963097

