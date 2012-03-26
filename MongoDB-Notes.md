# Disk usage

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

Ideally we'd avoid using `noprealloc` and somehow crank the initial file size down to something like 4MB but not sure how easy that is to do in a maintainable way.

The files are mostly empty so compress very well, initially at least:

    evdb@candice /usr/local/var/mongodb $ ls -lh default.*
    -rw-------  1 root  wheel    64K 26 Mar 10:17 default.0.gz
    -rw-------  1 root  wheel   127K 26 Mar 10:17 default.1.gz
    -rw-------  1 root  wheel    16K 26 Mar 10:17 default.ns.gz

