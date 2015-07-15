## How to capture Analytics for your plugin ##

BuildFire provides a way for developers to track plugin views and user actions with minimal setup so they can retrieve all these analytical data later.

These events will be sent to our analytics server and then forwarded to the developer [segment.io](https://segment.io/) account which will be set by the developer. Our Integration with segment.io will allows developers to receive events at any of the endpoints supported by segment.io [here](https://segment.io/integrations).

Events will be also accessible to BuildFire, apps White Labeler and the app owner so it is very important not to use it to send sensitive information such as user passwords or anything that may violate users privacy.

### Tracking Views: ###

Views can be tracked using the trackView function:

`buildfire.analytics.trackView([event name],[meta data obj]);`

Arguments:

1. `[event name]`: The name of the view you wish track

2. `[meta data obj]`: Any extra information you would like to add to the user event (Optional)

	
Example:

`buildfire.analytics.trackView('contact-us');`

***


### Tracking Actions: ###

User actions such as a button click for example can be tracked using the trackAction function:
`buildfire.analytics.trackAction([event name],[meta data obj]);`

Arguments:

1. `[event name]`: The name of the action you wish track

2. `[meta data obj]`: Any extra information you would like to add to the user event (Optional)

	
Example:

`buildfire.analytics.trackAction('add-entry', { totalEntries : myTotalEntries } );`