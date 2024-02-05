**Ingest(ing) content** is done using MetaArchive's [Conspectus](https://github.com/MetaArchive/public-documentation/wiki/Conspectus) tool. 

* Content is packaged into [Archival Units (AUs)](https://github.com/MetaArchive/public-documentation/wiki/AUs-%E2%80%90-Archival-Units) and put on a [staging server](https://github.com/MetaArchive/public-documentation/wiki/Staging-Server).
* A  [plugin](https://github.com/MetaArchive/public-documentation/wiki/Plugin) is written to point the LOCKSS network to the location of the content on the staging server.
* The [LOCKSS daemon](https://github.com/MetaArchive/public-documentation/wiki/LOCKSS#lockss-daemon) copies (ingests) content from the staging server via [the HTTP GET method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET).
* LOCKSS daemons do not encrypt or compress copied content.
* AUs are copied across the network.

For more, see the technical workflow: [Ingest Content](https://github.com/MetaArchive/public-documentation/wiki/Ingest-Content).

For other ingest methods, see [LOCKSS documentation Ingest Content](https://www.lockss.org/use-lockss/how-lockss-works#ingest-content).

