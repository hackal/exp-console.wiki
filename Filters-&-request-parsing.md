
# Request parsing & filters

  Here you can find how to make filters and structure of our data

## Request parsing
We parse every we-request that:
1.  Is __post__ request
2.  Is sent to an api which user has in settings
    
Extracted info is then passed to other components which handles displaying.

__Structure of parsed event__ (TimeLineItem.js)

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

## Filters

Filters are simple data and functions which evaluates if the request is okay or not. They can be used in many situations. E.g. want to check if email is tracked in lower-case or phone number has a plus sign as a first letter? Use filters!

### How to create one

Go to *./devtools/ext/filters.js* and find member ____list__. Append this array by a object which has to includes:

| name  | type | description  |
|:-------:|:-------:|--------|
| active | __boolean__ | whether the filter is in use or not |
| message | __string__ | message which will be displayed when the item won’t pass the filter |
| params| __string__ or __array__ | name of one or multiple parameters which will be passed to test function |
|fatal| __boolean__ | true if the mistake is fatal, item's error will have red color |
|wholeBulk| __boolean__ | __if true__ the the test function will be called only once for one request. __Not__ passing the filter will result in error in all Items that were in a request <br>__if false__ the test function will be called for every item in a request.|
|test| __function__ | used to determined if the __item/request__ passed through the filter. Return __true if__ the item/request passed and __false__ otherwise. The test function needs to have same amount of parameters as you defined in __params__.|

Fuh! Pretty __complicated__? Don’t worry the next example should make it easier to understand.

### Example
In this example we will filter the Items which don’t have timestamp defined.
```js
{
   active:  false,
   message:  'This request does not have a timestamp',
   params:  'timestamp',
   fatal:  'false',
   wholeBulk:  false,
   test (timestamp) {
 	return  !!timestamp
   }
}
```
So every Item will be put through the test function and those with timestamp not defined will have a error msg "_This request does not have a timestamp_" next to their body.