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

2/ Build a package with CUDA support

    bazel build --config=opt --config=cuda //tensorflow/tools/pip_package:build_pip_package