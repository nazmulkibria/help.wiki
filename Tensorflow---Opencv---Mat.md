	cv::Mat image = cv::imread("0002.png", CV_LOAD_IMAGE_COLOR);
	const float * source_data = (float*) image.data;
	Tensor image_batch(DT_FLOAT, TensorShape({1, 160, 160, 3}));
	auto input = image_batch.tensor<float, 4>();
	std::vector<cv::Mat> three_channels;
  
        cv::split(image, three_channels);
  
        // Now I can access each channel separately
       for(int i=0; i<image.rows; i++)
       {
         for(int j=0; j<image.cols; j++)
         {
      	   for(int k=0;k<3;k++)
      	   {
      	      float source_value = (float) three_channels[k].at<uchar>(i,j);
	      input(0, i, j, k) = source_value;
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