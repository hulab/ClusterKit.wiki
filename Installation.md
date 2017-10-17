<p align="center">
  <img src="https://github.com/hulab/ClusterKit/blob/master/Resources/git_banner.png" width=434 />
</p>

----------------

# Basic Install

### CocoaPods

ClusterKit is available through [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your `Podfile`:

```ruby
pod 'ClusterKit'
```

### Carthage

With [Carthage](https://github.com/Carthage/Carthage), add the following to your `Cartfile`:

```ruby
github "hulab/ClusterKit"
```

# MapKit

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

# GoogleMaps

> **Note:** These instructions are only for the case where you have a `Podfile`
> that declares `use_frameworks!` in it. If your `Podfile` doesn't have `use_frameworks!` in it, please use the `'ClusterKit/GoogleMaps'` subspec directly:
> ```ruby
> pod 'ClusterKit/GoogleMaps'
> ```

As GoogleMaps is still a static framework, ClusterKit for GoogleMaps is not available as a framework dependency.
if you aim to integrate ClusterKit with GoogleMaps, you will need few more steps:

1. In your project, create a group named `ClusterKit`.
2. Download `GMSMapView+ClusterKit.h` and `GMSMapView+ClusterKit.m` from `ClusterKit/GoogleMaps`.
3. Add the files to your project by right clicking on the `ClusterKit` group and selecting "Add Files to ..." (Make sure you select the target as your app target to avoid undefined symbols issue).
4. *In Swift projects*: Add a bridging header file with `#import "GMSMapView+ClusterKit.h"` (note the relative path).
