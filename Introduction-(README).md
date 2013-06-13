Chrome Platform Analytics is a Javascript library supporting the use of Google Analytics (GA) from Chrome Platform Application (and Extensions).

## Features

* Familiar to existing Google Analytics users.
* Provides an "app-centric" model different from the web-centric official javascript GA libraries.
* Provides support for both Closure and Traditional Javascript projects.

## Requirements

* Users of this library must adhere to the [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy).
* A new Google Analytics app property and profile. [Details](https://support.google.com/analytics/answer/2614741?hl=``en)

## Example

    // if you're using the closure compiler...
    goog.require('analytics.getService');
    var service = analytics.getService('ice_cream_app');
    tracker = service.getTracker('UA-XXXXX-X');  // Supply your GA Tracking ID.

    // Send an AppView hit each time a new screen/view is shown/loaded in your app.
    tracker.sendAppView('MainView');

    // if you want to report an event.
    tracker.sendEvent('Flavor', 'Choose', 'Chocolate');

Then add the following to the permissions block of your manifest.json file:

    "permissions": [
      "https://www.google-analytics.com/",
      "storage"
    ],