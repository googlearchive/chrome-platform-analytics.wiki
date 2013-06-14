Use of the Chrome Platform Analytics library has privacy implications for users of your application. Information collected using this library may be sent to the Google Analytics servers. In order to use the library you must abide by [Google Analytics Policies](https://developers.google.com/analytics/devguides/collection/protocol/policy). Those policies address such issues as:

1. Notifying users about your tracking practices.
1. Obtaining consent from your end users, or providing them with the ability to opt-out of tracking.
1. Not uploading personally identifying information.

The Chrome Platform Analytics library provides support for runtime opt-out from tracking. That means you can implement tracking in your code, then invoke a single method `config.setTrackingPermitted(boolean)` to opt a user in or out of tracking. This means you don't need to pepper your code with conditions to block tracking when a user is opted out.

EXAMPLES: