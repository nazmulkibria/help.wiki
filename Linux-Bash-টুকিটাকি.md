1. How to use `ls`, `|` and `grep` command together in a bash for loop command?

Example: 	``for i in `ls | grep op*.lo | grep -v op*.lo-2.params`; do ar -t $i; done``

2. Invert `grep` option in linux bash?

Example: ``grep -v``

3. How to use auto increment variable in linux bash to rename bunch of files?

Example:
	
	let "var++"

	cp /root/.cache/ebitstate.o ./$var.o

	let "var++"

	cp /root/.cache/dcompile.o ./$var.o

4. Search some text in files in linux:

	`grep -rnw './' -e 'CAFFE_STATIC'`


# RSYNC Command

From your local machine:

    rsync -chavzP --stats user@remote.host:/path/to/copy /path/to/local/storage

From your local machine with a non standard ssh port:

    rsync -avz -e "ssh -p $portNumber" user@remote.host:/path/to/copy /local/path

Or from the remote host, assuming you really want to work this way and your local machine is listening on SSH:

    rsync -chavzP --stats /path/to/copy user@host.remoted.from:/path/to/local/storage

See [rsync man](http://www.manpagez.com/man/1/rsync/) for an explanation of my usual switches.

[credit [stackoverflow](https://stackoverflow.com/a/9090859/3553155)]

# Search Exact File Name

If I want to search exact op.h filename

    locate -r "^\(.*/\)op.h$"

# VirtualBox host to guest or guest to host copy through clipboard not working

    $ killall VBoxClient
    $ VBoxClient-all

# Get count of all files in directories

    find . -type f | wc -l