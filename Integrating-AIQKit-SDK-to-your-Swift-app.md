# AIQKit iOS SDK Integration for Swift 
AIQKit is an Objective-C library that you can install via Cocoapods and integrate AIQ for your Swift app

To get started, copy the Podfile from this demo project to your project.

Run `pod install`

Once you have successfully install AIQKit, you will need to create a swift bridging header and add it to your project.

##Tips
[How to manually add ObjectiveC bridging file](https://bencoding.com/2015/04/15/adding-a-swift-bridge-header-manually/)

See the sample bridging file in the sample project: 
[https://github.com/aiqtech/aiqkit-swift-demo/blob/master/aqi-swift-demo-swift-Bridging-Header.h](https://github.com/aiqtech/aiqkit-swift-demo/blob/master/aqi-swift-demo-swift-Bridging-Header.h)

You can refer to the sample swift code in this sample project:

[AppDelegate.swift](https://github.com/aiqtech/aiqkit-swift-demo/blob/master/aiq-swift-demo/AppDelegate.swift)

[ViewController.swift](https://github.com/aiqtech/aiqkit-swift-demo/blob/master/aiq-swift-demo/ViewController.swift)