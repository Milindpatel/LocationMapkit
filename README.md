# LocationMap

A one-screen UIKit app that asks for location permission and shows where you are on an Apple Map (MapKit + Core Location).

- Zooms to your location on the first GPS fix, then lets you pan freely.
- A tracking button (bottom right) re-centres and follows you.
- If location access is off, it explains why and offers a shortcut to Settings.

## Running

Open `LocationMap/LocationMap.xcodeproj` in Xcode and run it on an iOS 15+ device or simulator. The project uses Swift 5. In the simulator, choose **Features → Location** to fake a position.

CI builds the app for the iOS Simulator on every push.
