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



**# Make your fixed model searvable with serving**

	from __future__ import absolute_import
	from __future__ import division
	from __future__ import print_function

	import tensorflow as tf
	from tensorflow.python.framework import graph_util
	import os
	import re


	model_path = './fixed_model.pb'

	with tf.Graph().as_default():

		with tf.Session() as sess:

		    # Retrieve the protobuf graph definition and fix the batch norm nodes
		    input_graph_def = sess.graph.as_graph_def()

		    with tf.gfile.GFile(model_path, 'rb') as fid:
			    serialized_graph = fid.read()
			    input_graph_def.ParseFromString(serialized_graph)
			    tf.import_graph_def(input_graph_def, name='')



		    # fix batch norm nodes
		    for node in input_graph_def.node:
		      if node.op == 'RefSwitch':
			 node.op = 'Switch'
		    for index in xrange(len(node.input)):
		      if 'moving_' in node.input[index]:
			node.input[index] = node.input[index] + '/read'
		      elif node.op == 'AssignSub':
			node.op = 'Sub'
		    if 'use_locking' in node.attr: del node.attr['use_locking']

		    converted_graph_def = graph_util.convert_variables_to_constants(sess, input_graph_def, ["embeddings"])

		    # Export inference model.
		    output_path = os.path.join(
			tf.compat.as_bytes('./servable'),
			tf.compat.as_bytes(str(1)))
		    print('Exporting trained model to', output_path)
		    builder = tf.saved_model.builder.SavedModelBuilder(output_path)

		    # Get input and output tensors
		    images_placeholder = sess.graph.get_tensor_by_name("input:0")
		    embeddings = sess.graph.get_tensor_by_name("embeddings:0")
		    phase_train_placeholder = sess.graph.get_tensor_by_name("phase_train:0")

		    # Build the signature_def_map.

		    prediction_signature = tf.saved_model.signature_def_utils.build_signature_def(
			inputs={'images': tf.saved_model.utils.build_tensor_info(images_placeholder),
				'phase': tf.saved_model.utils.build_tensor_info(phase_train_placeholder)},
			outputs={
			    'embeddings': tf.saved_model.utils.build_tensor_info(embeddings)
			},
			method_name = tf.saved_model.signature_constants.PREDICT_METHOD_NAME)

		    legacy_init_op = tf.group(
			tf.tables_initializer(), name='legacy_init_op')

		    builder.add_meta_graph_and_variables(
			sess, [tf.saved_model.tag_constants.SERVING],
			signature_def_map={
			    'calculate_embeddings': prediction_signature,
			})

		    builder.save()
		    print('Successfully exported model to')
