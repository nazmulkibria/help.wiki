	cv::Mat image = cv::imread("0002.png", CV_LOAD_IMAGE_COLOR);
	const float * source_data = (float*) image.data;
	Tensor image_batch(DT_FLOAT, TensorShape({1, 160, 160, 3}));
	auto input = image_batch.tensor<float, 4>();
	for (int y = 0; y < height; ++y) {
	    const float* source_row = source_data + (y * width * depth);
	    for (int x = 0; x < width; ++x) {
		const float* source_pixel = source_row + (x * depth);
		for (int c = 0; c < depth; ++c) {
		    const float* source_value = source_pixel + c;
		    //std::cout << *source_value << std::endl;
		    input(0, y, x, c) = *source_value;
		}
	    }
	}
	Tensor phase_train(DT_BOOL, TensorShape());
	phase_train.scalar<bool>()() = false;

	std::vector<std::pair<string, tensorflow::Tensor>> inputs = {
	    { "input", image_batch },
	    { "phase_train", phase_train },
	};    
	std::vector<Tensor> outputs;
	Status run_status = session->Run(inputs, {"embeddings"}, {}, &outputs);


Your output will be the first element of the vector (outputs[0]) though. This is where the 0 appears ;).