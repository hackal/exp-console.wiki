# Structs
We used this data structure in our app.
### TimelineItem

| name        | type           | description  |
|:-------------:|:-------------:|-----|
|name| __string__ | display title |
|type| __string__ | used to determine which vue component will be used |
|value| __object__ | general info passing, mainly used for event & update properties |
|path| __string__ | on which path was the event tracked |
|host| __string__ | site host |
|errors| __array__ | array of [errors](https://github.com/hackal/exp-console/wiki/Structures#error), will be displayed on the item |
|timestamp| __number__ | used for sorting, is divided by 1000 to match exponea’s format |
|getId| __function__ | used for used for __parsed item__ and __raw request__ linking |
|id| __number__ | internal id caching, __do not__ change it |


[Described here](https://github.com/hackal/exp-console/wiki/Filters-&-request-parsing#request-parsing).<br>TimelineItem is unified data structure for displaying any item on __Events page__.
### Error

|name|type|description|
|:-----:|----|----|
|msg|__string__ |  message that will be displayed on mouse-hovered|
|fatal|__boolean__| indicates if the error is warning or fatal-error. If __true__ -> error will be red. Yellow __otherwise__|

[Described here](https://github.com/hackal/exp-console/wiki/Filters-&-request-parsing#filters).<br>Used in __Events page__ to indicate __Item__ has an error. 