Chrome Platform Analytics is a Javascript library supporting the use of Google Analytics (GA) from Chrome Platform Application (and Extensions).

## Features

* Familiar to existing Google Analytics users.
* Provides an "app-centric" model appropriate to Chrome Apps (and different from the web-centric approach of the official GA Javascript libraries.)
* Provides support for both Closure and Traditional Javascript projects.
* Library level support for opt-out makes it easy to disable tracking in your app.

## Requirements

* Users of this library must adhere to the [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy). Notably you must permit your users to opt-out of analytics tracking (see example below).
* A new Google Analytics app property and profile. [Details](https://support.google.com/analytics/answer/2614741?hl=``en)

## Examples

### Initialize service objects

    // if you're using the closure compiler...
    goog.require('analytics.getService');
    var service = analytics.getService('ice_cream_app');
    tracker = service.getTracker('UA-XXXXX-X');  // Supply your GA Tracking ID.

### Track app view changes

    // Send an AppView hit each time a new screen/view is shown/loaded in your app.
    tracker.sendAppView('MainView');

### Track events

    // if you want to report an event.
    tracker.sendEvent('Flavor', 'Choose', 'Chocolate');

### Support opt-in/opt-out

    service.getConfig().addCallback(
        function(config) {
          var permitted = myApp.askUser('Allow anonymous usage tracking.');
          config.setTrackingPermitted(permitted);
          // Once this is done, the library will automatically stop
          // sending information to Google Analytics and persist the state.
        });

### Configuring your app
The library needs permission to communicate with Google Analytics. You can do this by adding the following to your manifest.json file:

    "permissions": [
      "https://www.google-analytics.com/",
      "storage"
    ],