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


