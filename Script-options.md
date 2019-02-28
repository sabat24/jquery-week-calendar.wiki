# jQuery week calendar options

This page documents every options you can use to configure the plugin.

## Agenda display options

- **date**: [Date | default: `new Date()`] – the date to start display with
- **minDate**: [Date | default: _null_] – you cannot browse the calendar before this date
- **maxDate**: [Date | default: _null_] – you cannot browse the calendar further
- **startOnFirstDayOfWeek**: [boolean, `function(calendar)`] – true means start on first day of week, false means starts on startDate. By default, if **daysToShow** is 5 or greater, then true, false otherwise
- **firstDayOfWeek**: [integer | default: _0_] – determines what day of the week to start on. 0 = sunday, 1 = monday etc.
- **daysToShow**: [integer | default: _7_] – determines how many days to show. Note that next/prev weekly navigation is still based on weeks rather than the number of days displaying.
- **displayOddEven**: [boolean | default: _false_] – should the columns be rendered alternatively using odd/even class
- **timeFormat**: [string | default: _"h:i a"_ ] – a format to use for times displayed by the calendar.
- **dateFormat**: [string | default: _"M d, Y"_ ] – a format to use for dates displayed in the calendar.
- **use24Hour**: [boolean | default: _false_] – renders timeslots in 24 hour time
- **useShortDayNames**: [boolean | default: _false_] – whether to use short day names for display in day column headers. Ie. 'Sun' instead of 'Sunday'.
- **businessHours**: [object | default: `{start: 8, end: 18, limitDisplay: false}`] – An object that specifies which hours within the day to render as business hours. If limitDisplay is true, then only business hours will be rendered. If false, then a whole day will be rendered with business hours timeslot headers styled differently.
- **timeslotHeight**: [integer | default: _20_] – the height of each timeslot in pixels. Calendar event text is scaled relative to the timeslot height.
- **timeslotsPerHour**: [integer | default: _4_] – the number of timeslots that will be available within an hour. Calendar events will stick to this grid if their correspondiong start and end times are based on the grid being used.
- **scrollToHourMillis**: [integer | default: _500_] – the time in milliseconds for the scroll animation to the current time on load of calendar events.
- **allowCalEventOverlap**: [boolean | default: _false_] – whether the calendar will allow events to overlap. Events will be moved or resized if necessary if they are dragged or resized to a location that overlaps another calendar event.
- **overlapEventsSeparate**: [boolean | default: _false_] – if true, events that overlap will be rendered separately without any overlap
- **showHeader**: [boolean | default: _true_] – whether to display the header.
- **buttons**: [boolean | default: _true_] – whether to display the navigation buttons of 'today', 'last week', 'next week'
- **buttonText**: [object | default: `{today : "today", lastWeek : "<", nextWeek : "">"}` ] – text to use for display in navigation buttons
- **switchDisplay**: [Object | default: `{}`] – display buttons on the top right corner of the calendar. This is an object with label as property names and number of day to sow as value.
- **height**: [ 'auto', `function(calendar)`] – a function that can return a height in pixels for the calendar. When you set option height to auto the height of whole calendar will be calculated based on timeslots. If the height of the calendar is less than the space it takes to render it, the calendar will scroll within the timeslot region while the day column headers will remain fixed.
- **minBodyHeight**: [integer | default: _100_] – the calendar body min height if not enough space to render calendar body within the given height function.
- **shortMonths**: [array | default : `['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']`] – months of the year in short format.
- **longMonths**: [array | default : `['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December']` – Months of the year in long format.
- **shortDays**: [array | default : `['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']`] – days of the week in short format
- **longDays**: [array | default : `['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']`] - days of the week in long format
- **eventHeader**: [`function(calEvent, calendar)`] – returns the event header string
- **eventBody**: [`function(calEvent, calendar)`] – returns the body string
- **headerSeparator**:: [string | default: `<br />`] – the separator to apply between day name and date
- **getHeaderDate**: [`function(date, calendar)`] – returns the calendar day headers
- **title**: [`function(date, calendar)`] – returns the calendar title. You can use following placeholders:
  - %start%: start date for the calendar
  - %end%: end date for the calendar
  - %date%: curent selected date
- **resizeEvent**: [string,false | default: _resize.weekcalendar_] – the event on which to bind calendar resize
- **hourLine**: [boolean | default: _false_] – renders a thin line to indicate the current time
- **responsive**: [object | default: _null_] - object containing breakpoints and settings objects for it. Enables settings sets at given screen width.
