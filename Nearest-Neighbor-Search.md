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

Brute Force:
------------

Here is the basic logic behind the brute force nearest neighbor algorithm:

1. Get the query point
2. Caclulate the distance between query point and every other point in data set
3. Keep track of the minimum distance and associated data point
4. Store result (data point with minimum distance)

These 4 steps are done by every thread in the GPU. Therefore the number of threads is equal to the number of query points.

Here is the cuda code snippet:

```
/**
* Kernel
* Executed on GPU
* Perform nearest neighbor search against data using queries
*/
__global__ void nn(Point *data, Point *queries, Point *result, int N)
{
  int global_id = blockDim.x * (gridDim.x * blockIdx.y + blockIdx.x) + threadIdx.x;
  if (global_id < N)
  {
    Point qpoint = &queries[global_id];  // get query point
    int min_i = 0;
    float min_distance = distance(qpoint, &data[0]);
    float t_distance = 0;
    for(int i = 1; i < N; i++)
    {
      t_distance = distance(qpoint, &data[i]);  // find distance between query point and data point
      if(t_distance < min_distance)
      {
        min_distance = t_distance;  // keep track of minimum distance
        min_i = i;
      }
    }
    result[global_id] = data[min_i];  // store result
  }
}

```

### Verifying Correctness

In order to verify the correctness of my brute force algorithm I compared the result of my algorithm
against the result of the [ANN library](https://www.cs.umd.edu/~mount/ANN/) method: ANNkd_tree::annkSearch(...)

KD Tree:
--------

Coming soon...


Results:
--------

Initial Result - The brute force version sees a marginal increase in running time while the kd-tree version seems to have a much more drastic increase as input size is increased
![initial result graph](images/initial_results.PNG)
