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
