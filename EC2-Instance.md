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

## 4. Usage
