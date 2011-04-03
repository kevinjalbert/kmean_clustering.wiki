#Purpose
The [K-Means Clustering](http://en.wikipedia.org/wiki/K-means_clustering "K-Means Clustering") algorithm is implemented in this program. A set of random points are generated and are clustered into K means, the clusters are progressively refined until the optimal clusters are found.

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