<a name="top" />

# Snowplow Mini Control Plane API 

Snowplow Mini Control Plane API is created for controlling and configuring the Snowplow Mini instance without ssh to it. You can use control plane from Snowplow Mini dashboard or you can send request to specific endpoint of the api with curl.

### Current Features

- Restart all snowplow apps:

  `curl -XPUT http://< the public ip>/controlplane/restartspservices`

  Restarts all the snowplow apps including Stream Collector, Stream Enrich, Elasticsearch Loader. 

__NOTE__: Since basic authentication is used in Snowplow Mini, you need to add "-u username:passwd" to all curl command above. "username" and "passwd" need to be replaced with your username and password which you determined in the beginning of the Snowplow Mini setup.  

### Roadmap
We are planning to add more features in new versions and some of these features are: 
- [Write domain name to Caddyfile for automatic TLS][write-domain-name-to-caddyfile-for-automatic-tls]
- [Change username and password for basic http authentication][change-username-and-password-for-basic-http-authentication]
- [Add apikey for Iglu authentication][add-apikey-for-iglu-authentication]
- [Put your own custom enrichments in Snowplow Mini][put-your-own-custom-enrichments-in-snowplow-mini]
- [Add external Iglu schema registry to snowplow-mini][add-external-iglu-schema-registry-to-snowplow-mini]

[Back to top](#top)
     
[write-domain-name-to-caddyfile-for-automatic-tls]: https://github.com/snowplow/snowplow-mini/issues/118

[change-username-and-password-for-basic-http-authentication]:
https://github.com/snowplow/snowplow-mini/issues/117

[add-apikey-for-iglu-authentication]: https://github.com/snowplow/snowplow-mini/issues/116

[put-your-own-custom-enrichments-in-snowplow-mini]: https://github.com/snowplow/snowplow-mini/issues/66

[add-external-iglu-schema-registry-to-snowplow-mini]:
https://github.com/snowplow/snowplow-mini/issues/62
