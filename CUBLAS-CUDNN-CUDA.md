### Check failed: status == CUDNN_STATUS_SUCCESS (4 vs. 0) CUDNN_STATUS_INTERNAL_ERROR

Very painful issue. It took long time to find a fix. Actually it happens when cublas handle crashes. Fix is simple

    sudo rm -rf ~/.nv/