**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [Implementation](https://github.com/torgovtsev/teamcalendar/wiki/Implementation) > [Domain model](https://github.com/torgovtsev/teamcalendar/wiki/Domain-model)** 

# Domain model for Calendar event:

![calendar event](http://s020.radikal.ru/i703/1511/e6/58fcdfaaa5d9.png)


# Data service for Calendar event

![data service](http://s017.radikal.ru/i407/1511/c7/7ac466ae36a6.png)

The part of Calendar event framefork is `CalendarEventService`. This service provide all operation with events.

Also for working with service needed implementing `SelectionCriteria`. The default values for `SelectionCriteria` provide into list:

* eventIds = new ArrayList<String>();
* userIds = new ArrayList<String>();
* eventTypesIds = new ArrayList<String>();
* infoIds = new ArrayList<String>();
* dateRange = null;