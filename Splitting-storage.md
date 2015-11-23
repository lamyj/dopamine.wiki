# Splitting the meta-data and bulk-data storage

Starting with version 0.4.0, the meta-data and the bulk data can be stored in
two separate databases, using
[directory-based storage](https://docs.mongodb.org/v2.4/reference/configuration-options/#directoryperdb)
in MongoDB.

## Configuration

The following steps should be run as root.

* Stop Dopamine and MongoDB
* In the MongoDB configuration file, set `directoryperdb` to `true`
* Migrate existing databases in sub-directories:
```
root=$(awk -F= '$1 ~ /dbpath/ { print $2 }' /etc/mongodb.conf)
for data in $(ls ${root}/*.0 2>/dev/null)
do
  owner=$(stat -c '%U:%G' ${data})

  db=$(basename ${data%.0})
  directory=${root}/${db}

  mkdir ${directory}
  if [ "${owner}" != "$(stat -c '%U:%G' ${directory})" ]
  then
    chown ${owner} ${directory}
  fi

  mv ${root}/${db}.* ${root}/${db}
done
```
* In the Dopamine configuration file,  set the `bulk_data` key in the
  `database`section to the name of the database that will store the bulk data
  (the meta-data and authorization collections will still be store in
  `database.dbname`)
* Start MongoDB and Dopamine


## Remote storage

Using directory-based storage, a database can be stored on a remote filesystem
and exposed to MongoDB either as a bind-mount or as a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link).
Dopamine and MongoDB should both be stopped before attempting this operation,
and the remote path must be writable by the MongoDB user.

To use a bind-mount:
```
rsync -a /var/lib/mongodb/my_db /remote/path
rm -rf /var/lib/mongodb/my_db/*
mount --bind /remote/path/my_db /var/lib/mongodb/my_db/
```

To use a symbolic link:
```
rsync -a /var/lib/mongodb/my_db /remote/path
rm -rf /var/lib/mongodb/my_db/*
ln -s /remote/path/my_db/ /var/lib/mongodb/
```
