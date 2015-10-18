#BuildFire Device Features
This section of `buildfire.js` helps you access different features on the device that normally wouldnt be accessible to a browser

##`buildfire.device.calendar`
### `buildfire.device.calendar.addEvent(event,callback)`
this function allows you to add an event to the devices calendar
#### Arguments
- `event` an object with the following properties
       * `title` a string representing the title of the event
       * `location (optional)` a string representing the location of the event 
       * `notes (optional)` a string of representing event notes
       * `startDate` a JavaScript Date property (not a string) representing the date and time of when the event begins
       * `endDate (optional)` a JavaScript Date property (not a string) representing the when event ends. if you leave empty the OS will default a value
       * `options` 
           * `firstReminderMinutes (optional)` minutes before the event before it reminds the user. Default is 60, pass in null for no reminder (alarm)
           * `secondReminderMinutes (optional)` minutes before the event before it reminds the user again. Pass in null for no reminder (alarm) 
           * `recurrence (optional)` a string with one of the following values [daily, weekly, monthly, yearly]
           * `recurrenceEndDate` a JavaScript Date that represents when the recurrence will end. Leave null to add events into infinity and beyond
        
- `callback` is a function that is called on completion with two arguments 
    - `error` an object with error information, null it no error
    - `result` an OS's return value of adding a calendar event

#### Example
```
 buildfire.device.calendar.addEvent(
                {
                    title: 'Dannys Birthday'
                    , location: '1950 Main st, NYC, NY'
                    , notes: 'Better bring a gift'
                    , startDate: new Date(2015, 10, 20, 8, 0, 0)
                    , endDate: new Date(2015, 10, 20, 10, 0, 0)
                    , options: {
                        firstReminderMinutes: 120
                        , secondReminderMinutes: 5
                        , recurrence: "yearly"
                        , recurrenceEndDate: new Date(2025, 6, 1, 0, 0, 0, 0, 0)
                    }
                }
                ,
                function (err,result) {
                    if (err)
                        alert(err);
                    else
                        alert('worked ' + JSON.stringify(result) );
                }
        );
```