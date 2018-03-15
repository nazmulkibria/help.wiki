### Simple build command: Debug
    mkdir Debug
    cd Debug
    cmake -DCMAKE_BUILD_TYPE=Debug ..
    make

### Simple build command: Release
    mkdir Release
    cd Release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make
### Another approach
	mkdir build
	cd build
	cmake ..
	cmake --build . --config Release
