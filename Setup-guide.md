<a name="top" />

# Setting up a Snowplow Mini instance

This page refers to version 0.4.0 of Snowplow Mini.

## Contents

- 1. [Overview](#overview)
- 2. [Security Group](#security-group)
- 3. [Choose AMI](#ami)
- 4. [Choose Instance Type](#instance-type)
- 5. [Configuration Instance](#instance-config)
- 6. [Add Storage](#storage)
- 7. [Tag Instance](#tag)
- 8. [Configure Security Group](#sec-group)
- 9. [Review](#review)
- 10. [Testing](#testing)
- 11. [Next steps](#next-steps)

<a name="overview" />

## 1. Overview

Snowplow Mini is, in essence, the Snowplow real time stack inside of a single image. It is an easily-deployable, single instance version of Snowplow that serves three use cases:

1. Giving a Snowplow consumer (e.g. an analyst / data team / marketing team) a way to quickly understand what Snowplow "does" i.e. what you put it at one end and take out of the other
2. Giving developers new to Snowplow an easy way to start with Snowplow and understand how the different pieces fit together
3. Giving people running Snowplow a quick way to debug tracker updates (because they can)

All setup for Snowplow Mini is done within the AWS Console and will incur small amounts of running
costs, depending on the size of the EC2 instance you select.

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

* Snowplow Stream Collector 0.11.0
* Snowplow Stream Enrich 0.12.0
* Snowplow Elasticsearch Sink 0.10.1
* Snowplow Iglu Server 0.2.0
* Elasticsearch 1.7.5
* Kibana 4.0.1
* Postgresql 9.5

Note: All services are configured to start automatically so everything should happily survive restarts/shutdowns.

To understand the flow of data please refer to the following diagram:

![snowplow-mini-topology][snowplow-mini-topology]

[Back to top](#top)

<a name="security-group" />

## 2. Security Group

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

<a name="ami" />

## 3. Choose AMI

In the EC2 Console UI select the `Launch Instance` button then select the `Community AMIs` button.
In the search bar enter `snowplow-mini-0.4.0` to find the needed AMI and then select it.

<a name="instance-type">

## 4. Choose Instance Type

As we are going to be running several applications in unison we recommend to use a `t2.medium` or
larger.

<a name="instance-config">

## 5. Configure Instance

If you created your Security Group in a different VPC than the default you will need to select the
same VPC in the Network field.

__NOTE__: If you select a custom VPC ensure that you select `Enable` for the Auto-assign Public IP
option.

<a name="storage">

## 6. Add Storage

Depending on how long you intend to run Snowplow Mini and how much data you intend to send/store you
will need to change the size of the block store accordingly.

For basic testing and debugging 8Gb should suffice.

We also recommend changing the `Volume Type` to GP2 from Magnetic for a smoother experience.

<a name="tag">

## 7. Tag Instance

Add any tags you like here.

<a name="sec-group">

## 8. Configure Security Group

Select the Security Group you created in Step 2.

<a name="review">

## 9. Review

Press the `Launch` button and select an existing key-pair, or create a new one, if you want to be
able to SSH onto the box.

<a name="testing" />

## 10. Testing

Once Snowplow Mini has finished initializing you can check that Snowplow Mini is running properly:

* Get the instances Public DNS and check the health status of the collector like so:
  - `curl http://<public dns>/health`
  - You should see a `200 OK` response

* Check the JSON returned by the Elasticsearch API:
  - `curl --user username:password http://<public dns>/elasticsearch`
  - You should see a `200 OK` response

* Send some events though the pipeline:
  - `curl http://<public dns>/i?e=pv`
  - `curl --user username:password http://<public dns>/elasticsearch/good/good/_count`
  - You should see a count of 1.

[Back to top](#top)

## 11. Next steps

Now that the Snowplow Mini instance is running you're ready to check out the [[Usage-guide]].

[Back to top](#top)

[snowplow-mini-topology]: img-v0.4.0/snowplow-mini-topology.jpg
[security-group-setup]: img-v0.4.0/security-groups-setup.png
[configure-instance]: img-v0.4.0/configure-instance.png
[nslookup-stackoverflow]: https://stackoverflow.com/a/3963097

