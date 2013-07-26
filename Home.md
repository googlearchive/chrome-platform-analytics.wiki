Chrome Platform Analytics (CPA) is a JavaScript library that lets you use [Google Analytics](http://www.google.com/analytics/) (GA) to measure user interactions in Chrome [Platform Apps](http://developer.chrome.com/apps/) and [Extensions](http://developer.chrome.com/extensions/).

## Features

* Familiar to existing Google Analytics users
* Provides an "app-centric" model appropriate for Chrome Platform Apps & Extensions (different from the web-centric official GA JavaScript libraries)
* Provides support for both Closure-based and traditional JavaScript projects.
* Library level support for opt-out makes it easy to build privacy-friendly apps
* Network aware (does not cause network errors when a user's device is offline)

## Approach

In general the Chrome Platform Analytics library follows the model established by well known Google Analytics tracking libraries:

* [GA analytics.js library](https://developers.google.com/analytics/devguides/collection/analyticsjs/)
* [GA ga.js library ](https://developers.google.com/analytics/devguides/collection/gajs/)
* and to a lesser extent the [GA Android SDK](https://developers.google.com/analytics/devguides/collection/android/v2/).

Many of the  features you're familiar with in those libraries are available in this library. CPA also provides some methods for specific types of hits, such as "event" and "appView". Whenever possible we recommend you use these logical API methods as they provide input validation, and promote improved readability in your code.

## Requirements

* Users of this library must adhere to the [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy). Notably you must permit your users to opt-out of analytics tracking.
* A Google Analytics ["App" tracking property](https://support.google.com/analytics/answer/2614741?)
* Knowledge of [how to use Google Analytics]( https://developers.google.com/analytics/devguides/collection/protocol/v1/).

## API Documentation

* (namespace) [`analytics`](http://googlechrome.github.io/chrome-platform-analytics/namespace_analytics.html) - How you access `analytics.GoogleAnalytics`. Start here.
* [`analytics.GoogleAnalytics`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_GoogleAnalytics.html) - How you access `analytics.Tracker` and `analytics.Config`.
* [`analytics.Tracker`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_Tracker.html) - How you send hits to Google Analytics.
* [`analytics.Config`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_Config.html) - How you inspect and manipulate the runtime configuration.

## Examples

### Initialize service objects

    // If you're using the closure compiler...
    goog.require('analytics.getService');

    // You'll usually only ever have to create one service instance.
    var service = analytics.getService('ice_cream_app');

    // You can create as many trackers as you want. Each tracker has its own state
    // independent of other tracker instances.
    var tracker = service.getTracker('UA-XXXXX-X');  // Supply your GA Tracking ID.

### Track app view changes

When starting your app, or changing "places" in your app, you should always send an AppView hit. AppView information appears in the "Real-Time" reporting section in Google Analytics reporting for your property.

    tracker.sendAppView('MainView');

### Track events

Track user actions using an [Event](https://support.google.com/analytics/answer/1033068). Events have an optional numeric value that is averaged together by Google Analytics.

    tracker.sendEvent('Flavor', 'Choose', 'Chocolate');

### Add privacy support (aka "opt-out")

In order to use Google Analytics (and therefore this library) you *must* allow the user to opt-out of tracking. This can be done using the `setTrackingPermitted(boolean)` method on the `analytics.Config` object. Passing false to this method will disable reporting of information to Google Analytics. This will be persisted across app sessions.

    service.getConfig().addCallback(
        function(config) {
          var permitted = myApp.askUser('Allow anonymous usage tracking?');
          config.setTrackingPermitted(permitted);
          // If "permitted" is false the library will automatically stop
          // sending information to Google Analytics and will persist this
          // behavior automatically.
        });

See [[Respecting-User-Privacy]] for more information on this topic.

### Configuring your app

The library needs permission to communicate with Google Analytics. This permission must be listed in your Chrome App's Manifest file. The `storage` permission is also required because user-specific settings are stored using Chrome's storage API.

    "permissions": [
      "https://www.google-analytics.com/",
      "storage"
    ],

If you are using the [Closure tools](https://developers.google.com/closure/), compile the Analytics code into your app the same way you compile in the Closure library or any other third-party Closure-style libraries. If not, include `google-analytics-bundle.js` in your app:

    <script src="google-analytics-bundle.js"></script>