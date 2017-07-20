# **1/ prewhitening (mean, standard deviation, variance based) in tensorflow c++ api:**

	int img_width = 100;
	int img_height = 100;
	int channel = 3;
	string output_name = "out_name";

	Tensor T_a(tensorflow::DT_FLOAT, tensorflow::TensorShape());
	T_a.scalar<float>()() = 1.0 / std::sqrt(img_width * img_height * channel);

	auto mean_op = Mean(root, resized, {1,2,3});
	auto sub_op =  Sub(root, resized, mean_op );
	auto square_op = Square(root, sub_op);
	auto sqrt_op = Sqrt(root, Mean(root, square_op, {1,2,3}));
	auto max_op = Maximum(root, sqrt_op, T_a);

	Mul(root.WithOpName(output_name), sub_op, Reciprocal(root, max_op));


	tensorflow::GraphDef graph;
	TF_RETURN_IF_ERROR(root.ToGraphDef(&graph));

	std::unique_ptr<tensorflow::Session> session(
	tensorflow::NewSession(tensorflow::SessionOptions()));
	TF_RETURN_IF_ERROR(session->Create(graph));
	TF_RETURN_IF_ERROR(session->Run({}, {output_name}, {}, out_tensors));


# **2/ Convert tensorflow checkpoint model file to pb file**


	"""
	Convert model.ckpt to model.pb
	"""

	from __future__ import absolute_import
	from __future__ import division
	from __future__ import print_function

	import tensorflow as tf
	from tensorflow.python.framework import graph_util

	# create a session
	sess = tf.Session()

	# import best model
	saver = tf.train.import_meta_graph('./model-20.meta') # graph
	saver.restore(sess, './model-20') # variables

	print ('Loaded')

	# get graph definition
	gd = sess.graph.as_graph_def()

	# fix batch norm nodes
	for node in gd.node:
	  if node.op == 'RefSwitch':
	    node.op = 'Switch'
	    for index in xrange(len(node.input)):
	      if 'moving_' in node.input[index]:
		node.input[index] = node.input[index] + '/read'
	  elif node.op == 'AssignSub':
	    node.op = 'Sub'
	    if 'use_locking' in node.attr: del node.attr['use_locking']

	# generate protobuf
	converted_graph_def = graph_util.convert_variables_to_constants(sess, gd, ["your_output_layer"])
	tf.train.write_graph(converted_graph_def, './', 'fixed_model.pb', as_text=False)

