### **Data Write Flow**

Application writes data bytes to a DFS output stream of a pre-created file using an HDFS client. The DFS output stream splits the data to packets and streams it to a replication pipeline of datanodes picked by the namenode per new block. The first DN on pipeline of the current block receives the packets from the client, forwards it to the next DN and stores the data locally.

RDMA vs. TCP - Client side [here] (https://github.com/Mellanox/r4h/wiki/Client--Write-Flow:-RDMA-vs.-TCP)

RDMA vs. TCP - Server side [here]  (https://github.com/Mellanox/r4h/wiki/Server--Write-Flow:-RDMA-vs.-TCP)


#### **Vanilla: HDFS over TCP diagram**
![alt text](https://github.com/Mellanox/r4h/blob/master/doc/images/HDFS_DATA_WRITE_FLOW.PNG "HDFS Write Flow")

#### **R4H: HDFS over RDMA diagram**
![alt text](https://github.com/Mellanox/r4h/blob/master/doc/images/R4H_DATA_WRITE_FLOW.PNG "R4H Write Flow")