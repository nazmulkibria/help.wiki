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


**Opencv build from souce for CentOS:**

We should build it with libpng, libjpeg, libtiff and libjasper as it conflicts sometime with existing version. Also it is helpful for easy use of opencv for loading or decoding image buffer.

	wget http://downloads.sourceforge.net/project/opencvlibrary/opencv-unix/2.4.9/opencv-2.4.9.zip
	unzip opencv-2.4.9
	cd opencv-2.4.9
	mkdir build
	cd build 
	cmake -D CMAKE_BUILD_TYPE=RELEASE \
	      -D CMAKE_INSTALL_PREFIX=/usr/local \
	      -D BUILD_opencv_gpu=OFF \
	      -D INSTALL_PYTHON_EXAMPLES=OFF \
	      -D BUILD_DOCS=OFF  \
	      -D BUILD_EXAMPLES=OFF  \
	      -D BUILD_opencv_apps=OFF \
	      -D BUILD_PACKAGE=OFF  \
	      -D BUILD_PERF_TESTS=OFF  \
	      -D BUILD_PNG=ON  \
	      -D BUILD_JPEG=ON  \
	      -D BUILD_TIFF=ON  \
	      -D BUILD_ZLIB=ON  \
	      -D BUILD_JASPER=ON \
	      -D BUILD_OPENEXR=ON  \
	      -D BUILD_SHARED_LIBS=ON  \
	      -D BUILD_TBB=OFF  \
	      -D BUILD_TESTS=OFF  \
	      -D BUILD_WITH_DEBUG_INFO=OFF  \
	      -D INSTALL_C_EXAMPLES=OFF \
	      -D ENABLE_PRECOMPILED_HEADERS=OFF \
	      -D BUILD_EXAMPLES=OFF ..
	make
	make install



# **Build any project with opencv in commandline linux**

	g++ -I/usr/local/include/opencv evaluate.cpp -o evaluate -lopencv_core -lopencv_imgproc -lopencv_highgui -lopencv_ml -lopencv_video -lopencv_features2d -lopencv_calib3d -lopencv_objdetect -lopencv_contrib -lopencv_legacy -lopencv_flann