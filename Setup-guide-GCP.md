<a name="top" />

# Setting up a Snowplow Mini instance

This page refers to version 0.6.3 of Snowplow Mini Setup Guide for Google Cloud Platform.

If you want to learn about Snowplow Mini setup on AWS, visit [[Setup-guide-AWS]].

## GCP

## Contents

- [Setting up a Snowplow Mini instance](#setting-up-a-snowplow-mini-instance)
  - [GCP](#gcp)
  - [Contents](#contents)
  - [1. Overview](#1-overview)
  - [2. Importing public tarballs to a GCP project](#2-importing-public-tarballs-to-a-gcp-project)
    - [large & xlarge & xxlarge](#large--xlarge--xxlarge)
  - [2. Create instance](#2-create-instance)
  - [4. Next steps](#4-next-steps)

<a name="overview" />

## 1. Overview

Snowplow Mini is, in essence, the Snowplow real time stack inside of a single image. It is an easily-deployable, single instance version of Snowplow that serves three use cases:

1. Giving a Snowplow consumer (e.g. an analyst / data team / marketing team) a way to quickly understand what Snowplow "does" i.e. what you put it at one end and take out of the other
2. Giving developers new to Snowplow an easy way to start with Snowplow and understand how the different pieces fit together
3. Giving people running Snowplow a quick way to debug tracker updates (because they can)

The software stack installed:

* Snowplow Stream Collector NSQ 0.13.0
* Snowplow Stream Enrich NSQ 0.21.0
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

<a name="import-tarball" />

## 2. Importing public tarballs to a GCP project

Our offering for GCP is 3 compressed tarballs for 3 different sized Snowplow Mini, produced through `gcloud`'s [`export`][gcloud-export] command. Simply put, they are Virtual Disk images exported in GCP format, a `disk.raw` file that has been tarred and gzipped.

To use them within GCP console, you need to import a tarball of your choice into your GCP project. You can use `gcloud` CLI utility to do that.

Browse [GCP docs][gcp-quickstart] to get started with `gcloud`.

Assuming you have `gcloud` setup and configured for your GCP project, use `gcloud`'s [`create`][gcloud-create] command to import a tarball of your choice into your GCP project.

A sample usage would be as following.

```
gcloud compute images create \
imported-sp-mini \
--source-uri \
https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-1-large-1561974558.tar.gz
```

Note that `imported-sp-mini` is a name of your choice for destination image and above URI is for large image, change it with your preferred version of Snowplow Mini.

| L / 2 vCPUs    | XL / 4 vCPUs  | XXL / 8 vCPUs
|:-------------:| :-----:| :---: |
| https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-large-1571912395.tar.gz      | https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-xlarge-1571912996.tar.gz | https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-xxlarge-1571914117.tar.gz |


You can find more about `gcloud compute images create` command [here][gcloud-create] for additional parameters.

After importing our tarball of your choice into your project, you should see it under `Images` on `Compute Engine`. 

To decide on which size of Snowplow Mini to choose, read on.

### large & xlarge & xxlarge

Until today, Snowplow Mini was being used inside AWS `t2.medium`, `n1-standard-1` in GCP, instances and it served well for demonstration purposes. However, we observed that Snowplow Mini started exceeding its initial motivation and machine resources started to become an obstacle, causing issues with Elasticsearch etc. This is why, Mini is available at 3 different sizes.

* `large` : Same image published so far. Elasticsearch has `4g` heap size and Snowplow apps has `0.5g` heap size. Recommended machine RAM is `8g`.
* `xlarge` : Double the large image. Elasticsearch has `8g` heap size and Snowplow apps has `1.5g` heap size. Recommended machine RAM is `16g`.
* `xxlarge` : Double the xlarge image. Elasticsearch has `16g` heap size and Snowplow apps has `3g` heap size. Recommended machine RAM is `32g`.

If you want, you can download [`large`][large] , [`xlarge`][xlarge] and [`xxlarge`][xxlarge] for other usages/purposes.

[Back to top](#top)

<a name="create-instance" />

## 2. Create instance

Go to `Compute Engine` on GCP console, select `Images` from menu on the left. You should see your imported image on the list. Select it then you should see `CREATE INSTANCE` button at the top of the page. Click on it.

![create-instance][create-instance]

![create-instance-2][create-instance-2]

![create-instance-3][create-instance-3]

Click `Create`.

These images show setup for `large` image. To setup `xlarge` or `xxlarge`, you should increase memory per above explanation of different sizes.

<a name="next-step" />

## 4. Next steps

Now that the Snowplow Mini instance is running you're ready to check out the [[Usage-guide]].

[Back to top](#top)

Do you have any issues with setup on GCP? Reach us at [gitter channel][gitter].


[snowplow-mini-topology]: img-v0.4.0/snowplow-mini-topology.jpg
[security-group-setup]: img-v0.4.0/security-groups-setup.png
[configure-instance]: img-v0.4.0/configure-instance.png

[large]: https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-large-1571912395.tar.gz
[xlarge]: https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-xlarge-1571912996.tar.gz
[xxlarge]: https://storage.googleapis.com/snowplow-mini/snowplow-mini-0-6-3-xxlarge-1571914117.tar.gz

[create-instance]: img-v0.6.0/create-instance.png
[create-instance-2]: img-v0.6.0/create-instance-2.png
[create-instance-3]: img-v0.6.0/create-instance-3.png

[gitter]: https://gitter.im/snowplow/snowplow-mini

[gcp-quickstart]: https://cloud.google.com/sdk/docs/quickstarts
[gcloud-create]: https://cloud.google.com/sdk/gcloud/reference/compute/images/create
[gcloud-export]: https://cloud.google.com/sdk/gcloud/reference/compute/images/export