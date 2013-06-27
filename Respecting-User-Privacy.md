Use of the Chrome Platform Analytics library has privacy implications for users of your application. Information collected using this library may be sent to the Google Analytics servers. In order to use the library you must abide by [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy). Those policies address such issues as:

1. Notifying users about your tracking practices.
1. Obtaining consent from your end users, or providing them with the ability to opt-out of tracking.
1. Not uploading personally identifying information.

In order to facilitate compliance with the Google Analytics policies this library provides built-in support to disable usage tracking. That support is both persistent (automatically remembers state in local storage) and dynamic (the library honors the setting automatically so you don't have to implement this manually). Tracking can be enabled or disabled using the `setTrackingPermitted(boolean)` method of [`analytics.Config`](http://googlechrome.github.io/chrome-platform-analytics/interface_analytics_Config.html).

The library does not provide a user interface. Your application must do this. See the [example applications](https://github.com/GoogleChrome/chrome-platform-analytics/tree/master/src/example) included in this repository for examples of how you might implement this.

Example:

    service.getConfig().addCallback(
        function(config) {
          var permitted = myApp.askUser('Allow anonymous usage tracking?');
          config.setTrackingPermitted(permitted);
          // If "permitted" is false the library will automatically stop
          // sending information to Google Analytics and will persist this
          // behavior automatically.
        });

Note that the underlying storage mechanism used to persist this setting is only accessible asynchronously. For this reason access to the representative `analytics.Config` object is asynchronous as well. See the demo applications for an example of how to accommodate this in your code.