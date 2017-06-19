In your WORKSPACE file define an external repository...

	new_local_repository(
	    name = "boost_thread",
	    path = "/usr/lib/x86_64-linux-gnu",
	    build_file = "boost_thread.BUILD"
	)

Create a boost_thread.BUILD file

	cc_library(
	   name = "lib",
	   srcs = ["libboost_thread.a"],
	   visibility = ["//visibility:public"],
	)

Then in your cc_binary rule add

	deps = ["@boost_thread//:lib",],

and throw in a

	linkstatic = 1


[ collected from https://stackoverflow.com/questions/43416410/how-can-i-link-a-system-library-statically-in-bazel ]
