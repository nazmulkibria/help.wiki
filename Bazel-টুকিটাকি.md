1/ Add external linking option along with `select` `linkopts`:

	linkopts = select({  
		"//tensorflow:darwin": ["-headerpad_max_install_names"],
		"//conditions:default": [],
	    })          
	    +
	    [
		"-lrt",
		"-lpthread",
	    ],
