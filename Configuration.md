# Configuring Dopamine

The path to the configuration file is loaded either from the
`DOPAMINE_TEST_CONFIG` environment variable or from
`/etc/dopamine/dopamine_conf.ini`. The configuration file follows the
[INI file format](https://en.wikipedia.org/wiki/INI_file) and may contain the
following sections. Unless specified, all keys are mandatory.

A minimal file, with no access restriction would look as follows:

```
[dicom]
allowed_peers = *
port = 11112

[database]
hostname = localhost
port = 27017
dbname = dopamine
indexlist=SOPInstanceUID;PatientName;PatientID;SeriesInstanceUID;SeriesDescription;StudyInstanceUID;StudyDescription

[authenticator]
type = None

[listAddressPort]
allowed=REMOTE
REMOTE=remote.example.com:11112
```

## `dicom` section

* `allowed_peers`: comma-separated list of AE Titles which are allowed to access
  the PACS or `*` to allow access to all AE Titles.
* `port`: TCP port on which Dopamine listens.


## `database` section

* `hostname`: host (name or IP address) of the MongoDB server.
* `port`: TCP port of the MongoDB server.
* `dbname`: name of the MongoDB database. Four collections will be created in
  this database: `datasets`, `authorization`, and the two
  [GridFS](https://docs.mongodb.org/manual/core/gridfs/) collections, `fs.files`
  and `fs.chunks`.
* `indexlist`: semi-colon separated list of ta keywords for which database
  indices must be created.

## `authenticator` section

* `type`: must be either `None` (no authentication is required),
  `CSV` (the usernames and passwords are stored in a CSV file) or `LDAP`
  (a LDAP directory or Active Directory is used for authentication).
* For the LDAP authenticator: `ldap_server`, `ldap_bind_user`, `ldap_base`,
  `ldap_filter`.
* For the CSV file authenticator: `filepath`.

## `logger` section

All logging is currently done on `stdout`.

* `priority`: `ERROR`, `WARNING`, `INFO` or `DEBUG`.

## `listAddressPort` section

This section lists the known destinations of the C-MOVE service.

* `allowed`: a comma-separated list of peer names.
* One peer declaration for each peer in the `allowed` key, with the form
  `NAME=host:port`, where `NAME` is the item of the `allowed` list, `host` is
  the name or IP address of the peer and `port` the TCP port to connect to.
