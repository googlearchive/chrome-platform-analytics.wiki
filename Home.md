Chrome Platform Analytics (CPA) is a JavaScript library that lets you use [Google Analytics](http://www.google.com/analytics/index.html) to measure user interactions in Chrome [Platform&nbsp;Apps](http://developer.chrome.com/apps/) and [Extensions](http://developer.chrome.com/extensions/).

**CONTENTS**

[Overview][#overview]

<ul style="margin-top: -3em;">
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#overview">Overview</a>
<ul>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#features">Features</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#approach">Approach</a></li>
</ul>
</li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#prerequisites">Prerequisites</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#api-reference-documentation">API Reference</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#how-to">How-To</a>
<ul>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#configure-your-app">Configure your app</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#initialize-service-objects">Initialize service objects</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#track-app-view-changes">Track app view changes</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#track-events">Track events</a></li>
<li><a href="https://github.com/GoogleChrome/chrome-platform-analytics/wiki#add-privacy-support-aka-opt-out">Add privacy support (aka "opt-out")</a></li>
</ul>
</li>
</ul>

## Overview

The [Google Analytics Platform](https://developers.google.com/analytics/devguides/platform/) lets you measure user interactions with your business across various devices and environments. The platform provides resources to collect, store, process, and report on user interactions. Chrome Platform Analytics (CPA) is a client library that lets you collect user interactions in Chrome Platform Apps (also known as Packaged Apps) and Extensions, and send them to the Google Analytics Platform.

### Features

Google Analytics users will find the Chrome Platform Analytics library very familiar. The library also:

* Familiar to existing Google Analytics users
* Provides an "app-centric" model appropriate for Chrome Platform Apps & Extensions (different from the web-centric official GA JavaScript libraries)
* Provides support for both Closure-based and traditional JavaScript projects.
* Library level support for opt-out makes it easy to build privacy-friendly apps
* Network aware (does not cause network errors when a user's device is offline)

### Approach

The Chrome Platform Analytics library generally follows the model established by well-known Google Analytics (GA) tracking libraries, including:

* the [analytics.js](https://developers.google.com/analytics/devguides/collection/analyticsjs/) library,
* the [ga.js](https://developers.google.com/analytics/devguides/collection/gajs/) library,
* and to a lesser extent the [GA Android SDK](https://developers.google.com/analytics/devguides/collection/android/v2/).

Many of the  features you're familiar with in the above libraries are available in the CPA library. The CPA library also provides methods for specific types of hits, such as "event" and "appView". Whenever possible we recommend you use these logical API methods, as they provide input validation and promote improved readability in your code.

## Prerequisites

Before you use the Chrome Platform Analytics library, you should:

* know [how to use Google Analytics]( https://developers.google.com/analytics/devguides/collection/protocol/v1/);
* be familiar with the [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy) (you must adhere to these plolicies; most notably you must permit your users to opt out of analytics tracking); and
* get a Google Analytics ["App" tracking property](https://support.google.com/analytics/answer/2614741?).

## API Reference Documentation

* (namespace) [`analytics`](http://googlechrome.github.io/chrome-platform-analytics/namespace_analytics.html) - How you access `analytics.GoogleAnalytics`. Start here.
* [`analytics.GoogleAnalytics`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_GoogleAnalytics.html) - How you access `analytics.Tracker` and `analytics.Config`.
* [`analytics.Tracker`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_Tracker.html) - How you send hits to Google Analytics.
* [`analytics.Config`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_Config.html) - How you inspect and manipulate the runtime configuration.

## How-To

### Configure your app

The library needs permission to communicate with Google Analytics. This permission must be listed in your Chrome App's Manifest file. The `storage` permission is also required because user-specific settings are stored using Chrome's storage API.

    "permissions": [
      "https://www.google-analytics.com/",
      "storage"
    ],

If you are using the [Closure tools](https://developers.google.com/closure/), compile the Analytics code into your app the same way you compile in the Closure library or any other third-party Closure-style libraries. Otherwise, include `google-analytics-bundle.js` in your app:

    <script src="google-analytics-bundle.js"></script>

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

In order to use Google Analytics (and therefore the CPA library) you *must* allow users to opt out of tracking. This can be done using the `setTrackingPermitted(boolean)` method on the `analytics.Config` object. Passing false to this method disables reporting of information to Google Analytics. This setting is  persisted across app sessions.

    service.getConfig().addCallback(
        function(config) {
          var permitted = myApp.askUser('Allow anonymous usage tracking?');
          config.setTrackingPermitted(permitted);
          // If "permitted" is false the library will automatically stop
          // sending information to Google Analytics and will persist this
          // behavior automatically.
        });

See [[Respecting-User-Privacy]] for more information on this topic.