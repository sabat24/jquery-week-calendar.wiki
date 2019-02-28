# Fork information
This is a forked repository from [themouette/jquery-week-calendar](https://github.com/themouette/jquery-week-calendar)

# jQuery Week Calendar

The jquery-week-calendar plugin provides a simple and flexible way of including a weekly calendar in your application. It is built on top of jquery and jquery ui and is inspired by other online weekly calendars such as google calendar.

## Requirements

Week calendar relies on jQuery 2.2.0 and jQuery-ui 1.11.2

## Features

- display of calendar events within a weekly grid
- calendar events can be supplied as an array, url or function returning json
- calendar events can be dragged, dropped and resized
- lots of callbacks for customizing the way events are rendered plus callbacks for drag, drop, resize, mouseover, click etc
- automatically scrolls to current time
- freebusy management
- multi-user management
- extend the core calendar event, users and free busys data structure with your own data
- highly configurable, enabling variable timeslots, readonly calendars, display of partial days, custom date formatting, direct manipulation of individual events for create, update, delete of events and much more.

## Getting Started

Once you have the code, getting started is as simple as calling the plugin on a container element:

`$("#calendar").weekCalendar();`

This will display the weekly calendar but in order to display some calendar events, you need to add them. Events can be supplied via an array of CalEvent objects which are described below. What’s probably more useful would be to supply a url or function that calls back to the calendar after fetching some json data. 

```js
$(document).ready(function() {
  $('#calendar').weekCalendar({
    events:[{"id":10182,
      "start":"2010-06-16T12:15:00+02:00",
      "end":"2010-06-16T13:15:00+02:00",
      "title":"Lunch with Mike"
    }, {
      "id":10182,
      "start":"2010-06-16T14:00:00+02:00",
      "end":"2010-06-16T15:00:00+02:00",
      "title":"Dev Meeting"
    }],
    freebusys: [
      {"start":"2010-06-16T12:15:00+02:00","end":"2010-06-16T13:15:00+02:00","free":false},
      {"start":"2010-06-16T14:00:00+02:00","end":"2010-06-16T15:00:00+02:00","free":false}
    ]
  });
});
```

## Calendar Events Data Structure

Calendar data can be supplied in a number of ways. The simplest is to supply an array of calendar events. Calendar events have the following format:

- id – [integer] – id of the calendar event
- title – [string] – The title for display in the calendar
- start – [date, ISO8601 String, IETF String or timestamp] – the start date / time of the event.
- end – [date, ISO8601 String, IETF String or timestamp] – the end date / time of the event.

You may also choose to return calendar data in another format where the top level data object contains an events array and an optional 'options' property. The options property is very useful for allowing you to override specific calendar options on a per data-set basis. This adds extra flexibility, but it also requires a re-rendering of the calendar if any options have changed so it can introduce a slightly less snappy experience for the user when they navigate calendar weeks or switch calendar data in other ways. The calendar does not discriminate between different options at this stage so be careful what you return in the 'options' property. Obviously this feature is better suited to some options than others.

```
data = {
  options : {
    timeslotsPerHour : 3
  },
  events : [ ... ]
}
```

Calendar events can contain any other data you may need. This can be useful when passed to any of the event callbacks for determining things such as whether an event should be draggable, or whether any additional classes should be added to the element. For example you may want to add a 'readonly' property to a calendar event in order to then use that property to prevent dragging, dropping, resizing and editing of the event.