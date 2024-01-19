In computer science, [serialization](https://en.wikipedia.org/wiki/Serialization) is when data is translated to a format that can be stored or transmitted and then reconstructed later.  

In MetaArchive, this often happens when [preparing content for ingest](https://github.com/MetaArchive/public-documentation/wiki/Prepare-Content-for-Ingest).  Examples include:

1. [Bagging](https://github.com/MetaArchive/public-documentation/wiki/Bags-and-Bagging) a group of files using tools like DART or Bagger, or
2. Zipping a group of files using a [file archiver](https://github.com/MetaArchive/public-documentation/wiki/File-archivers-and-zipping) like WinZip or 7-Zip.

Serialization can be useful when preparing content for ingest into the [LOCKSS](https://github.com/MetaArchive/public-documentation/wiki/LOCKSS) network since a single [checksum](https://github.com/MetaArchive/public-documentation/wiki/Checksum) for a group of bagged/zipped files can be created and checked thereby reducing the servers' work during [polling and voting](https://github.com/MetaArchive/public-documentation/wiki/Polling-and-Voting).

