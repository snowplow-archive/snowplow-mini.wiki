<a name="top" />

# Setting up a Snowplow Mini instance

This page refers to version 0.6.0 of Snowplow Mini Setup Guide for Amazon Web Services.

If you want to learn about Snowplow Mini setup on GCP, visit [[Setup-guide-GCP]].

## AWS

## Contents

  - [1. Overview](#1-overview)
  - [2. Security Group](#2-security-group)
  - [3. Choose AMI](#3-choose-ami)
  - [4. Choose Instance Type](#4-choose-instance-type)
  - [5. Configure Instance](#5-configure-instance)
  - [6. Add Storage](#6-add-storage)
  - [7. Tag Instance](#7-tag-instance)
  - [8. Configure Security Group](#8-configure-security-group)
  - [9. Review](#9-review)
  - [10. Next steps](#10-next-steps)

<a name="overview" />

## 1. Overview

Snowplow Mini is, in essence, the Snowplow real time stack inside of a single image. It is an easily-deployable, single instance version of Snowplow that serves three use cases:

1. Giving a Snowplow consumer (e.g. an analyst / data team / marketing team) a way to quickly understand what Snowplow "does" i.e. what you put it at one end and take out of the other
2. Giving developers new to Snowplow an easy way to start with Snowplow and understand how the different pieces fit together
3. Giving people running Snowplow a quick way to debug tracker updates (because they can)

All setup for Snowplow Mini is done within the AWS Console and will incur small amounts of running costs, depending on the size of the EC2 instance you select.

As of `0.6.0`, we offer 3 different images for 3 new sizes of Snowplow Mini.

To decide on which size of Snowplow Mini to choose, read on.

### large & xlarge & xxlarge

Until today, Snowplow Mini was being used inside AWS `t2.medium`, `n1-standard-1` in GCP, instances and it served well for demonstration purposes. However, we observed that Snowplow Mini started exceeding its initial motivation and machine resources started to become an obstacle, causing issues with Elasticsearch etc. This is why, `0.6.0` is available at 3 different sizes.

* `large` : Same image published so far. Elasticsearch has `4g` heap size and Snowplow apps has `0.5g` heap size. Recommended machine RAM is `8g`.
* `xlarge` : Double the large image. Elasticsearch has `8g` heap size and Snowplow apps has `1.5g` heap size. Recommended machine RAM is `16g`.
* `xxlarge` : Double the xlarge image. Elasticsearch has `16g` heap size and Snowplow apps has `3g` heap size. Recommended machine RAM is `32g`.


This service is available as an EC2 image within the AWS Community AMIs in the following regions:

**large**

- ap-northeast-1: ami-0fd6a4c05cc1eb9da
- ap-northeast-2: ami-08adf7d0b86dddfd4
- ap-south-1: ami-0f8218d30a430cd1f
- ap-southeast-1: ami-0941a0715b2814c19
- ap-southeast-2: ami-5d22823f
- ca-central-1: ami-7576fb11
- eu-central-1: ami-02b2b9bfe840c6f65
- eu-west-1: ami-0813d2c758117f626
- eu-west-2: ami-ced025a9
- sa-east-1: ami-079c82f8ffb40ef85
- us-east-1: ami-341b004b
- us-east-2: ami-0b9c596082f8ae4df
- us-west-1: ami-1011fe73
- us-west-2: ami-8f93b4f7

**xlarge**

- ap-northeast-1: ami-0081e58740ab8b4b6
- ap-northeast-2: ami-0901738aced9b577d
- ap-south-1: ami-0f36aa55f4c529e87
- ap-southeast-1: ami-041c1d8bdc7ca2230
- ap-southeast-2: ami-7a268618
- ca-central-1: ami-9a74f9fe
- eu-central-1: ami-0e743865aae1dfb10
- eu-west-1: ami-028a203c82718be38
- eu-west-2: ami-8bdd28ec
- sa-east-1: ami-088aceb11ae4e6681
- us-east-1: ami-a4170cdb
- us-east-2: ami-0d9c7adeb8e5f5919
- us-west-1: ami-386d825b
- us-west-2: ami-0190b779

**xxlarge**

- ap-northeast-1: ami-04f862ac5175d41e4
- ap-northeast-2: ami-0559df95a066f4bf8
- ap-south-1: ami-075ed382862d3111b
- ap-southeast-1: ami-0d064c7b8a294140f
- ap-southeast-2: ami-8f2787ed
- ca-central-1: ami-b861ecdc
- eu-central-1: ami-09f753f8729adfd1d
- eu-west-1: ami-0cb1494b6490d1be9
- eu-west-2: ami-f5d72292
- sa-east-1: ami-0aa451d005cfe3994
- us-east-1: ami-62170c1d
- us-east-2: ami-02dce718eccba2196
- us-west-1: ami-0e6a856d
- us-west-2: ami-659eb91d

The software stack installed:

* Snowplow Stream Collector NSQ 0.13.0
* Snowplow Stream Enrich NSQ 0.18.0
* Snowplow Elasticsearch Loader 0.10.2
* Snowplow Iglu Server 0.3.0
* Elasticsearch-OSS 6.3.1
* Kibana-OSS 6.3.1
* Postgresql 9.5
* NSQ v1.0.0-compat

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
In the search bar enter `snowplow-mini-0.5.0` to find the needed AMI and then select it.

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

## 10. Next steps

Now that the Snowplow Mini instance is running you're ready to check out the [[Usage-guide]].

[Back to top](#top)

Do you have any issues with Snowplow Mini setup on AWS? Reach us at [gitter channel][gitter].

[snowplow-mini-topology]: img-v0.4.0/snowplow-mini-topology.jpg
[security-group-setup]: img-v0.4.0/security-groups-setup.png
[configure-instance]: img-v0.4.0/configure-instance.png

[gitter]: https://gitter.im/snowplow/snowplow-mini
