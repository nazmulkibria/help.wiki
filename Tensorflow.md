#enable cuda gpu based building in tensorflow c++

`bazel build -c opt --config=cuda /path`

#run tensorflow program on single gpu: apply following command in a particular shell and the run your program with something like `bazel-bin/tensorflow/examples/test_tf/test_tf`

`export CUDA_VISIBLE_DEVICES=1`

[to see detail](http://stackoverflow.com/questions/34775522/tensorflow-mutiple-sessions-with-mutiple-gpus?answertab=active#tab-top)

#loading models in c++ api:

[stackoverflow](http://stackoverflow.com/questions/35508866/tensorflow-different-ways-to-export-and-run-graph-in-c)

if you can use and load your tensorflow model in python you can easily export with a python snippet. You will get a single file which contains graphs and weights. see the python snippet:

                `init = tf.variables_initializer(tf.global_variables(), name="nInit")

                for variable in tf.trainable_variables():
                    tensor = tf.constant(variable.eval())
                    tf.assign(variable, tensor, name="nWeights")

                tf.train.write_graph(sess.graph_def, '../models/facenet/20170131-234652/', 'tfnet_graph.pb', as_text=False)`

now in c++ code implemention:

`Status load_cpp_tf_model(const std::string& graph_file_name, std::unique_ptr<tensorflow::Session>* session)
{

    tensorflow::GraphDef graph_def;
    Status load_graph_status =
        ReadBinaryProto(tensorflow::Env::Default(), graph_file_name, &graph_def);

    if (!load_graph_status.ok()) 
    {
      return tensorflow::errors::NotFound("Failed to load compute graph at '",
                                          graph_file_name, "'");
    }

    session->reset(tensorflow::NewSession(tensorflow::SessionOptions()));
    Status session_create_status = (*session)->Create(graph_def);
    
    if (!session_create_status.ok()) 
    {
      return session_create_status;
    }

    std::vector<tensorflow::Tensor> out;
    std::vector<string> vNames;

    int node_count = graph_def.node_size();

    for (int i = 0; i < node_count; i++) 
    {
        auto n = graph_def.node(i);

        if (n.name().find("nWeights") != std::string::npos) 
        {
            vNames.push_back(n.name());
        }
    }

    TF_RETURN_IF_ERROR((*session)->Run({}, vNames, {}, &out));

    return Status::OK();

}
`

other links:

[link2](https://medium.com/jim-fleming/loading-a-tensorflow-graph-with-the-c-api-4caaff88463f)

[link3](https://medium.com/@hamedmp/exporting-trained-tensorflow-models-to-c-the-right-way-cf24b609d183)

