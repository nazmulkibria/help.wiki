### **Build Opencv from source in linux:**

	git clone https://github.com/opencv/opencv.git
	cd opencv
	mkdir build
	cd build
	cmake -D CMAKE_BUILD_TYPE=RELEASE \
	      -D CMAKE_INSTALL_PREFIX=/usr/local \
	      -D WITH_CUDA=ON \
	      -D ENABLE_FAST_MATH=1 \
	      -D CUDA_FAST_MATH=1 \
	      -D WITH_CUBLAS=1 \
	      -D INSTALL_PYTHON_EXAMPLES=OFF \
	      -D INSTALL_C_EXAMPLES=OFF \
	      -D BUILD_EXAMPLES=OFF ..

 
if configuration is successfully done apply following command:

    make all -j4

Finally install it

    sudo make install

