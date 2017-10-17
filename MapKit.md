<p align="center">
  <img src="https://github.com/hulab/ClusterKit/blob/master/Resources/git_banner.png" width=434 />
</p>

----------------

# MapKit

## Installation

### CocoaPods

ClusterKit for MapKit is defined as a subspec in [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your `Podfile`:

```ruby
pod 'ClusterKit/MapKit'
```

#### Import the framework

###### Objective-C:

```objective-c
#import <ClusterKit/MKMapView+ClusterKit.h>
```

###### Swift:

```swift
import ClusterKit
```

### Carthage

ClusterKit for MapKit is defined as a submodule in its dynamic framework.

#### Import the framework

###### Objective-C:

```objective-c
#import <ClusterKit/MKMapView+ClusterKit.h>
```

###### Swift:

```swift
import ClusterKit.MapKit
```

## Usage

### Configure the cluster manager

```objective-c
CKNonHierarchicalDistanceBasedAlgorithm *algorithm = [CKNonHierarchicalDistanceBasedAlgorithm new];
self.mapView.clusterManager.algorithm = algorithm;
self.mapView.clusterManager.annotations = annotations;
```

### Handle interactions in the map view's delegate

```objective-c
- (void)mapView:(MKMapView *)mapView regionDidChangeAnimated:(BOOL)animated {
    [mapView.clusterManager updateClustersIfNeeded];
}

- (void)mapView:(MKMapView *)mapView didSelectAnnotationView:(MKAnnotationView *)view {
    
    if ([view.annotation isKindOfClass:[CKCluster class]]) {
        CKCluster *cluster = view.annotation;
        
        if (cluster.count > 1) {
            [mapView showCluster:cluster animated:YES];
        }
    }
}
```
