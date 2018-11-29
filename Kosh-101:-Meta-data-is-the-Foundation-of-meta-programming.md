When the fundamental approach to development is meta-programming, one of the most critical components of our infrastructure is a meta-data repository.  Kosh is a data model currently instantiated in Postgres that provides a catalogue for a Data Lake/Repository as well as storing the operational meta-data for Bot executed ingestion and curation activities.

The fundamental unit of the data model is a 'datastore'.  While we tend to picture a relational database when we think of datastore can be take a variety of forms:
* A Relational Database instantiated in Oracle, SQLServer, Hive, etc.
* A Filesystem or File Share
* A REST endpoint that returns data
* A Document repository such as Documentum
* A real-time data stream from a messaging system.

Each of these types of datastores are characterized by different types of meta-data and require different types of crawlers for capturing the meta-data.  The DataSpider code that is part of this open source project is specifically oriented to collect meta-data for relational database sources but the basic principles will be the same for other types of datastores.
