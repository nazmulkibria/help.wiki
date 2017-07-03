1. How to use `ls`, `|` and `grep` command together in a bash for loop command?

Example: 	``for i in `ls | grep op*.lo | grep -v op*.lo-2.params`; do ar -t $i; done``

2. Invert `grep` option in linux bash?

Example: ``grep -v``