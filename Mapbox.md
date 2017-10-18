<p align="center">
  <img src="https://github.com/hulab/ClusterKit/blob/master/Resources/git_banner.png" width=434 />
</p>

----------------

# Mapbox

## Installation

### CocoaPods

ClusterKit For Mapbox is available through [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your `Podfile`:

```ruby
pod 'ClusterKit/Mapbox'
```

## Usage

### Configure the cluster manager

###### Objective-C

```objective-c
CKGridBasedAlgorithm *algorithm = [CKGridBasedAlgorithm new];
self.mapView.clusterManager.algorithm = algorithm;
self.mapView.dataSource = self;
self.mapView.clusterManager.annotations = annotations;
```

###### Swift

```objective-c
let algorithm = CKNonHierarchicalDistanceBasedAlgorithm()
mapView.clusterManager.algorithm = algorithm
mapView.clusterManager.annotations = annotations
```

### Handle interactions in the map view's delegate

###### Objective-C

```objective-c
- (void)mapView:(MGLMapView *)mapView regionDidChangeAnimated:(BOOL)animated {
    [mapView.clusterManager updateClustersIfNeeded];
}

- (void)mapView:(MGLMapView *)mapView didSelectAnnotation:(nonnull id<MGLAnnotation>)annotation {
    CKCluster *cluster = (CKCluster *)annotation;
    
    if (cluster.count > 1) {
        UIEdgeInsets edgePadding = UIEdgeInsetsMake(40, 20, 44, 20);
        MGLMapCamera *camera = [mapView cameraThatFitsCluster:cluster edgePadding:edgePadding];
        [mapView setCamera:camera animated:YES];
    }
}
```

###### Swift

```swift
func mapView(_ mapView: MGLMapView, regionDidChangeAnimated animated: Bool) {
    mapView.clusterManager.updateClustersIfNeeded()
}

func mapView(_ mapView: MGLMapView, didSelect annotation: MGLAnnotation) {

    if let cluster = annotation as? CKCluster, cluster.count > 1 {
        let edgePadding = UIEdgeInsetsMake(40, 20, 44, 20)
        let camera = mapView.cameraThatFitsCluster(cluster, edgePadding: edgePadding)
        mapView.setCamera(camera, animated: true)
    }
}
```