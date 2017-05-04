#enable cuda gpu based building in tensorflow c++

`bazel build -c opt --config=cuda /path`

#run tensorflow program on single gpu: apply following command in a particular shell and the run your program with something like `bazel-bin/tensorflow/examples/test_tf/test_tf`

`export CUDA_VISIBLE_DEVICES=1`

[to see detail](http://stackoverflow.com/questions/34775522/tensorflow-mutiple-sessions-with-mutiple-gpus?answertab=active#tab-top)

#loading models in c++ api:

[stackoverflow](http://stackoverflow.com/questions/35508866/tensorflow-different-ways-to-export-and-run-graph-in-c)

[link2](https://medium.com/jim-fleming/loading-a-tensorflow-graph-with-the-c-api-4caaff88463f)

[link3](https://medium.com/@hamedmp/exporting-trained-tensorflow-models-to-c-the-right-way-cf24b609d183)

