# Configuring Dopamine

Dopamine is configured both through a static configuration file, which requires
a restart after a change, and through the database defined in the configuration
file.

## Configuration file

The path to the configuration file is specified on the command line when running
Dopamine, through the `-f` option. The configuration file follows the
[INI file format](https://en.wikipedia.org/wiki/INI_file) and may contain the
following sections. Unless specified, all keys are mandatory.

A typical file, with no access restriction, would look as follows:

```
[dicom]
allowed_peers = *
port = 11112
ae_title = MYPACS

[database]
hostname = localhost
port = 27017
dbname = dopamine
indexlist=SOPInstanceUID;PatientName;PatientID;SeriesInstanceUID;SeriesDescription;StudyInstanceUID;StudyDescription

[authenticator]
type = None

[peers]
STATION=192.168.1.1:11112

[logger]
priority=WARNING
destination=file
path=/var/log/dopamine.log
```

### `dicom` section

* `allowed_peers`: comma-separated list of AE Titles which are allowed to access
  the PACS or `*` to allow access to all AE Titles.
* `port`: TCP port on which Dopamine listens.
* `ae_title`: name of this Dopamine instance.


### `database` section

* `hostname`: host (name or IP address) of the MongoDB server.
* `port`: TCP port of the MongoDB server.
* `dbname`: name of the MongoDB database. Four collections will be created in
  this database: `datasets`, `authorization`, and the two
  [GridFS](https://docs.mongodb.org/manual/core/gridfs/) collections, `fs.files`
  and `fs.chunks`.
* `bulk_data`: optional name of the database storing the bulk data. cf. [[Splitting-storage]]
* `indexlist`: semi-colon separated list of ta keywords for which database
  indices must be created.

### `authenticator` section

* `type`: must be either `None` (no authentication is required),
  `CSV` (the usernames and passwords are stored in a CSV file) or `LDAP`
  (a LDAP directory or Active Directory is used for authentication).
* For the LDAP authenticator: `ldap_server`, `ldap_bind_user`, `ldap_base`,
  `ldap_filter`.
* For the CSV file authenticator: `filepath`.

### `logger` section

All logging is currently done on `stdout`.

* `priority`: `ERROR`, `WARNING`, `INFO` or `DEBUG`.
* `destination`: `console` to log on `stdout` or `file` to log in a file
* For the `file` destination: `path`.

### `peers` section

This *optional* section lists the TCP/IP informations of all known peers, e.g.
for the C-MOVE service. Each known peer is declared on a single line, with the
form `NAME=host:port`, where `NAME` is the item of the `allowed` list, `host` is
the name or IP address of the peer and `port` the TCP port to connect to.

## In-database configuration

The authorizations are stored in the `authorization` collection of the main
database. By default, no authorization is stored, and hence no service is
accessible. Each authorization entry is a document with the following fields:

* `service`: the service targeted by this entry (`Echo`, `Store`, `Query`,
  `Retrieve`, or `*` to match all services).
* `principal_name`: the [principal](https://en.wikipedia.org/wiki/Principal_%28computer_security%29)
  allowed for this entry. This field can also take the special values `"*"` (to
  target all principals) or `""` (the empty string) to target unauthenticated
  users.
* `dataset`: a set of constraints that the data set contained in the query must
  match for the access to be granted.

For unrestricted access, the collection must then contain two entries:

```json
{ "service": "*", "principal_name": "", "dataset": { } }
```

and

```json
{ "service": "*", "principal_name": "*", "dataset": { } }
```
