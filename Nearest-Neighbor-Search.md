Nearest Neighbor Search
=======================

Overview:
---------
The experiment is to compare the performance of brute force and kd-tree implementations of the nearest neighbor search problem on the GPU. The brute force algorithm is very regular and maps well to the GPU architecture while the kd-tree algorithm is irregular and does not map well to the GPU architecture. However the expected running time for kd-tree algorithm is O(NlogN) whereas brute force is O(N<sup>2</sup>)  (N here represents the number of records in both the query and data set). This trade-off leads to an important question: 

When designing efficient algorithms should we prioritize asymptotic time complexity or mapping the algorithm to the device architecture? 

My experiment tries to answer this question.

Control Flow:
-------------

Here is the basic control flow of the nearest neighbor experiment (implemented in driver.py):
![control flow](images/control_flow_nn.png)


Results:
--------

Initial Result - The brute force version sees a marginal increase in running time while the kd-tree version seems to have a much more drastic increase as input size is increased
![initial result graph](images/initial_results.PNG)
