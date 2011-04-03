#Purpose
The [K-Means Clustering](http://en.wikipedia.org/wiki/K-means_clustering "K-Means Clustering") algorithm is implemented in this program. A set of random points are generated and are clustered into K means, the clusters are progressively refined until the optimal clusters are found.

#Background
A set of random data points are present in a 2-D space. The purpose of K Mean Clustering is to assign each data point a cluster identifier, this results in _k_ clusters for all the data points. To perform this clustering, a set of _k_ centroids are placed randomly into to the 2-D space. The centroids are just unique points that represent the mean location of their cluster.

A cluster is formed by assigning a data point to the closest centroid. The initial centroid locations may not be in the optimal location based on the cluster, and so the centroid will move to the mean location of their cluster (which might be a new location). The movement of cendroids can cause the data points to switch their cluster identification because of the new location of the closer cluster. The centroid move to adjust the clusters so that no more movement is found, eventually the clusters are in an optimal configuration.

The terminating condition so that the optimal cluster configuration is when the total Residual Sum of Squares (\(RSS_\textrm{total})\) stops changing. The individual (\(RSS_k)\) of a cluster represents how tightly fitted the cluster is by measuring the total inter-cluster distance. By globally minimizing the inter-cluster distances the clusters are as compact as can be. Thus, by moving the centroids to the mean location of their cluster, the RSS value will always decrease due by compacting the cluster (the sum of the point to centroid distance shrinks). When the RSS value stops changing then the centroids are not moving, which means the clusters are not compacting anymore.

##Math
Mathematically, the following tries to explain the concept of K Mean Clustering:

-----
The RSS of a single cluster (\(RSS_k\)) represents the inter-cluster distance. The RSS of _k_ cluster is calculated as follows:
\[RSS_k = \sum_{i=1}^n |centroid_k-point_i|^2 \]

The total RSS of all the clusters (\(RSS_\textrm{total}\)) represents the total inter-cluster distance. The total RSS is calculated as follows:
\[RSS_\textrm{total} = \sum_{i=1}^k RSS_k \]

#Features
* Able to specify the number of random data points (normal distribution).
* Able to specify the number of clusters.
* Visualization of the clusters.
* Visualization of convergence of the cluster, using the Residual Sum of Squares (RSS) measure.
* _All options and features are found in the [[Options]] page_

#Algorithm
The pseudo code of the K Mean Clustering algorithm is shown in the following code segment:

```python
# Generate random points
dataPoints = random(numberOfPoints)

# Create the initial centroids and clusters
centroids = random(k)
clusters = self.configure_clusters(centroids, dataPoints)

# Loop till algorithm is done
notDone = True
lastRSS = 0
while (notDone):

  # Find Residual Sum of Squares of the clusters
  clusterRSS = []
  for i in range(k):
    clustersRSS.append(self.get_cluster_RSS(clusters[i], centroids[i]) / numberOfPoints)
  currentRSS = sum(clustersRSS)

  # See if the kmean algorithm has converged, i.e., RSS stopped changing
  if (currentRSS == lastRSS):
    notDone = False
  else:
    lastRSS = currentRSS

  # Update each of the centroids to the new mean location of the cluster's data points
  for i in range(k):
    centroids[i] = self.new_centroid(clusters[i])

  # Reconfigure the clusters to the new centroids
  clusters = self.configure_clusters(centroids, dataPoints)
```