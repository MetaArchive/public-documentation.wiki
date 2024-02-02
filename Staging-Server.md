## Definitions

A **staging server** is a location where [archival units (AUs)](https://github.com/MetaArchive/public-documentation/wiki/Archival-Units-(AUs)) are placed to await ingest into the MetaArchive [LOCKSS](https://github.com/MetaArchive/public-documentation/wiki/LOCKSS) network.  A [plugin](https://github.com/MetaArchive/public-documentation/wiki/Plugin) is used to "show" the LOCKSS network where the incoming AUs are located.

**Staging Server/Web Server/Harvest Server** - A server that is open to the public or controlled access for the MetaArchive network to be used for crawling the content.  MetaArchive members add content to a staging server where it is harvested first for testing, and once a test crawl is successful, the content is harvested from the staging server into 5 of the MetaArchive network’s LOCKSS servers.

![Ingest](https://github.com/MetaArchive/public-documentation/blob/main/MetaArchive%20Cooperative/attachments/Ingest_02.png)

## Setting up an Amazon S3 bucket as a MetaArchive staging server

This documentation describes the process for setting up an Amazon S3 bucket as a MetaArchive staging server. MetaArchive member representatives can share this document with their institutional IT staff and coordinate with them to implement the necessary configurations. MetaArchive members that have successfully configured and ingested content via this S3 method are also available for consultation. MetaArchive member representatives, their admins, and IT staff should verify that the policy configurations documented herein do not conflict with other institutional policies on access to computing resources. Note that the costs associated with this are for storage and data transfer and if you currently do not pay for either in your local environment it may not be cost effective over setting up a local server. 

### Pre-Ingest AWS S3 Bucket Configuration

#### Properties

* Static website hosting

Create the S3 bucket. On the Properties tab for the bucket choose “Static website hosting” and click “Use this bucket to host a website”. For Index document put “index.html”. Note the value of the Endpoint which will be something like <http://your-bucket-name.s3-website-your-region.amazonaws.com> (i.e. <http://your-bucket-name.s3-website-us-west.amazonaws.com>). 

* Server access logging

Turning on “Server access logging” is recommended to be able to monitor and troubleshoot any issues. To do this select “Enable logging” under “Server access logging” and choose a previously created S3 bucket to store your logs.

#### Permissions

+ Access Control List

On the Permissions tab under “Public Access” select “Everyone” and check “List objects”. There will be a warning that, “This bucket will have public access.” Notify the system admin because Amazon will email a warning that the bucket is public. 

+ Bucket Policy
<!-- REVIST 2024-01-19 KH -- We'll need to update these links once we get the new properties repo in play (waiting on Clay Miller)  -->
The current [Bucket Policy is on GitHub](https://github.com/hannahlwang/metaarchive-s3-bucket-policy). Replace your-bucket-name, and cidr-for-local-testing, and replace IPs with the [MetaArchive Allow List](http://admin.metaarchive.org/protected/network/ips/metaarchive.ips) (credentials are listed on this [wiki page](https://wiki.metaarchive.org/metawiki/index.php/Credentials)).