### apply this command in your console where you will run your caffe | tensorflow application

    export GLOG_minloglevel=2
    export TF_CPP_MIN_LOG_LEVEL=2

### caffe log remove from code
Just add below line in your c++ code at **src/caffe/net.cpp** in Init method and build caffe:

    fLI::FLAGS_minloglevel=3;
Partial view of the function where this line should be added:

    template <typename Dtype>
    void Net<Dtype>::Init(const NetParameter& in_param) {

      fLI::FLAGS_minloglevel=3;


      // Set phase from the state.
      phase_ = in_param.state().phase();
      // Filter layers based on their include/exclude rules and
      // the current NetState.
      NetParameter filtered_param;
      FilterNet(in_param, &filtered_param);
      LOG(INFO) << "Initializing net from parameters: " << std::endl
                << filtered_param.DebugString();
      // Create a copy of filtered_param with splits added where necessary.
      NetParameter param;
      InsertSplits(filtered_param, &param);
      // Basically, build all the layers and set up their connections.
      name_ = param.name();

      .
      .
      .
      .
Set log level according to your necessity.<br>
Credit: https://stackoverflow.com/questions/37397262/disable-glogs-loginfo-logging/48314468#48314468