Nearest Neighbor Search
=======================

Overview:
---------
The experiment is to compare the performance of brute force and kd-tree implementations of the nearest neighbor search problem on the GPU. The brute force algorithm is very regular and maps well to the GPU architecture while the kd-tree algorithm is irregular and does not map well to the GPU architecture. However the expected running time for kd-tree algorithm is O(NlogN) whereas brute force is O(N<sup>2</sup>)

Control Flow:
-------------

Here is the basic control flow of the nearest neighbor experiment:
![control flow](images/control_flow_nn.png)
