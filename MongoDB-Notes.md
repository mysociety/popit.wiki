## Disk usage

MongoDB stores each database in files prefixed with the database name. It pre-allocates space in these files by filling them with '0's. When the file fills up it uses the next file that is already created, and triggers the creation of the next file, which is twice the size of the earlier one or the maximum size.

This means that creating a new database leads to 3 files being written to disk (two db files, one index file). The size, and the prealloc can be controlled using the `smallfiles` and `noprealloc` switches:

    evdb@candice /usr/local/var/mongodb $ ls -lh
    -rw-------  1 root  wheel    64M 26 Mar 10:17 default.0
    -rw-------  1 root  wheel   128M 26 Mar 10:17 default.1
    -rw-------  1 root  wheel    16M 26 Mar 10:17 default.ns
    -rw-------  1 root  wheel    16M 26 Mar 10:17 smallfiles.0
    -rw-------  1 root  wheel    32M 26 Mar 10:17 smallfiles.1
    -rw-------  1 root  wheel    16M 26 Mar 10:17 smallfiles.ns
    -rw-------  1 root  wheel    16M 26 Mar 10:18 smallfiles_noprealloc.0
    -rw-------  1 root  wheel    16M 26 Mar 10:18 smallfiles_noprealloc.ns

Ideally we'd avoid using `noprealloc` and somehow crank the initial file size down to something like 4MB, but not sure how easy that is to do in a maintainable way.

The files are mostly empty so compress very well, initially at least:

    evdb@candice /usr/local/var/mongodb $ ls -lh default.*
    -rw-------  1 root  wheel    64K 26 Mar 10:17 default.0.gz
    -rw-------  1 root  wheel   127K 26 Mar 10:17 default.1.gz
    -rw-------  1 root  wheel    16K 26 Mar 10:17 default.ns.gz

## Indexes etc

Note that Mongoose does not know about old schemas that it had, so if there are significant changes to the schema you may need to clear out old index manually from the database. For example if changing a field name of a `unique: true` field the old index remains and will still trigger for new documents, although the value checked will be `null`.

## Database existence checking

MongoDB creates new database when you first connect to them, as it does collections. To check if a database exists or not I believe that checking if it is in the output of the `listDatabases` command is the best approach.

For our purposes it is probably best to maintain a database of existing database - this allows us to map an instance key to the database, as well as map domains to the instance and to manage instances that have been suspended or archived. This database can also be used to create info pages on each instance so that they can be findable through a central register.

## Database locking

> At the moment locking is process level, rather than database or collection. Meaning that if you get a large update that would have to move all rows into a *new* datafile for one of your DBs/collections, it'll also block all of your other small ones, including reads in some cases.

Need to follow up on this and see if it would cause actual problems for our intended use, and where on the roadmap a resolution for it is.