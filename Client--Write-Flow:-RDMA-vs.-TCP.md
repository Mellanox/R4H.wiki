 | Client Write Flow | RDMA | TCP
--- | --- | --- | --- 
1.|	Application creates a file using DistributedFileSystem and provided with a DFSOutputStream for this file | | 
2.|	Application writes data bytes on the DFSOutputStream which calculates checksum, copies and stores the data to internal packet buffer | writes to preregistered direct buffer | writes to byte array
3.|	Each packet is queued to the DataStreamer which creates a connection to the first datanode on the pipeline for the current block that was picked by the namenode and sends the packets | qeues an asynchroniuse work elelment to the HW to transfer the direct buffer with zero-copy and kernel bypass | sends the pakcet's byte array on a socket stream with a buffer copy through the kernel TCP stack
4.| DataStreamers receives acks for sent packets, verifies reply message and enforce sequence order | Single context on DataStreamer for sending packets and receiving acks | seperated ResponseProccessor thread for receiving the acks
4.| Once a block size is exceeded, the DataStreamer sends request to the namenode for new block and creates a connection to the first node on the new pipeline.