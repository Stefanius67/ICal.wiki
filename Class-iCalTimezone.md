<a name="icaltimezone"></a>
Full name:     **\SKien\iCal\iCalTimezone**    
Parent class:    **[\SKien\iCal\iCalComponent](./Class-iCalComponent)**  

---

### Class representing a ical conform timezone (VTIMEZONE).




**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.5">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.5</a> 
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) ||
| [addTimezoneProp](#addtimezoneprop) |Adds a further Timezone Property (daylight or standard).|
| [createTimeoffsetList](#createtimeoffsetlist) |Creates a list containing all changes between daylight saving time.|
| [findTimeOffset](#findtimeoffset) |Finds the matching timeoffset for the given date.|
| [fromFile](#fromfile) |Creates an iCal timezone from the first VTIMEZONE definition within a file.|
| [fromTimezone](#fromtimezone) |Creates the full iCal timezone description for the given PHP timezone and datespan.|
| [getTimezoneProps](#gettimezoneprops) |Get all Timezone Property (daylight or standard) for this timezone.|
| [getTZID](#gettzid) |Returns the iCal timezone ID.|
| [setTZID](#settzid) |Sets the iCal timezone ID.|
| [writeData](#writedata) |Write the component data to the Writer instance.|
|**Inherited methods**| |
| [addAttendee](#addattendee) |Adds further attendees to the item.|
| [addExcludeDate](#addexcludedate) |Adds further date(s) to exclude from the recurrent list.|
| [addRDate](#addrdate) |Adds further RDate value(s) to the recurrent list.|
| [createAlarm](#createalarm) |Creates and embed an alarm item.|
| [createRecurrentItems](#createrecurrentitems) |Creates all items resulting from a RRule and/or RDates.|
| [getAlarm](#getalarm) |Gets an embedded alarm component.|
| [getAttendees](#getattendees) ||
| [getCategories](#getcategories) ||
| [getClassification](#getclassification) ||
| [getComment](#getcomment) |Returns the comment.|
| [getDescription](#getdescription) ||
| [getDuration](#getduration) ||
| [getEnd](#getend) |Gets the end timestamp of the item.|
| [getHtmlDescription](#gethtmldescription) ||
| [getLastModified](#getlastmodified) ||
| [getLocation](#getlocation) ||
| [getPriority](#getpriority) ||
| [getRecurrentDates](#getrecurrentdates) |Builds the list of recurrent dates.|
| [getRRule](#getrrule) ||
| [getStart](#getstart) ||
| [getState](#getstate) ||
| [getSubject](#getsubject) ||
| [getTransparency](#gettransparency) ||
| [getUID](#getuid) ||
| [hasHtmlDescription](#hashtmldescription) ||
| [hasRecurrentItems](#hasrecurrentitems) |Checks, if the item has further, recurrent siblings.|
| [setAlarm](#setalarm) |Creates an alarm with given properties and attach it to the item.|
| [setCategories](#setcategories) |Set/add categories to the item.|
| [setClassification](#setclassification) ||
| [setComment](#setcomment) |Sets a comment to this timezone instance.|
| [setDescription](#setdescription) ||
| [setDuration](#setduration) ||
| [setExtProperty](#setextproperty) |Sets an extended property.|
| [setHtmlDescription](#sethtmldescription) ||
| [setLastModified](#setlastmodified) ||
| [setLocation](#setlocation) ||
| [setOrganizer](#setorganizer) |Sets the organizer of the item.|
| [setPriority](#setpriority) ||
| [setRRule](#setrrule) |Sets the RRULE definition.|
| [setStart](#setstart) ||
| [setState](#setstate) ||
| [setSubject](#setsubject) ||
| [setTransparency](#settransparency) ||
| [setUID](#setuid) ||
| [validate](#validate) |Validates a instance.|
| [writeData](#writedata) |Write the item data to the Writer instance.|

## Methods

### __construct



```php
public iCalTimezone::__construct(\SKien\iCal\iCalendar $oICalendar)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oICalendar` | **\SKien\iCal\iCalendar**  |  |


[[go to top]](#icaltimezone)

---
### addTimezoneProp
Adds a further Timezone Property (daylight or standard).


```php
public iCalTimezone::addTimezoneProp(\SKien\iCal\iCalTimezoneProp $oProp) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oProp` | **\SKien\iCal\iCalTimezoneProp**  |  |


[[go to top]](#icaltimezone)

---
### createTimeoffsetList
Creates a list containing all changes between daylight saving time.


```php
public iCalTimezone::createTimeoffsetList() : void

```
The array contains the pairs DateTimeFrom => TimeOffset in ascending
order.



**See Also:**
- [\SKien\iCal\iCalTimezone::$aTimeOffsetList](Class-iCalTimezone#$atimeoffsetlist)

[[go to top]](#icaltimezone)

---
### findTimeOffset
Finds the matching timeoffset for the given date.


```php
public iCalTimezone::findTimeOffset(string|int $dateTime) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dateTime` | **string &#124; int**  |  |

**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### fromFile
Creates an iCal timezone from the first VTIMEZONE definition within a file.


```php
public static iCalTimezone::fromFile(string $strFilename, \SKien\iCal\iCalendar $oICalendar) : \SKien\iCal\iCalTimezone

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |
| `oICalendar` | **\SKien\iCal\iCalendar**  |  |

**Return Type:** *\SKien\iCal\iCalTimezone*

created instance

[[go to top]](#icaltimezone)

---
### fromTimezone
Creates the full iCal timezone description for the given PHP timezone and datespan.


```php
public iCalTimezone::fromTimezone(string $strTZID, int $uxtsFrom, int $uxtsTo) : void

```
Since the time boundaries generally represent the earliest and latest dates
that occur in this calendar, the from/to timestamps are shifted forward/backward
by one year to ensure that all changes between daylight saving time and standard
time are taken into account.
Unlike "normal" time zone definitions, which usually work with recurring rules for
multiple time periods, this generated definition specifies a set of RDATE's for the
same offset changes between daylight saving and standard time within the specified
period (Simply because DateTimeZone::getTransitions() returns the information in this
form...).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTZID` | **string**  |  |
| `uxtsFrom` | **int**  |  |
| `uxtsTo` | **int**  |  |


**See Also:**
- <a target="_blank" href="https://www.php.net/manual/en/timezones.php">https://www.php.net/manual/en/timezones.php</a> 

[[go to top]](#icaltimezone)

---
### getTimezoneProps
Get all Timezone Property (daylight or standard) for this timezone.


```php
public iCalTimezone::getTimezoneProps() : \SKien\iCal\iCalTimezoneProp[]

```



**Return Type:** *\SKien\iCal\iCalTimezoneProp[]*



[[go to top]](#icaltimezone)

---
### getTZID
Returns the iCal timezone ID.


```php
public iCalTimezone::getTZID() : string

```



**Return Type:** *string*



**See Also:**
- [\SKien\iCal\iCalTimezone::setTZID()](Class-iCalTimezone#settzid)

[[go to top]](#icaltimezone)

---
### setTZID
Sets the iCal timezone ID.


```php
public iCalTimezone::setTZID(string $strTZID) : void

```
NOTE: This is not identical to the corresponding PHP timezone!!
(usually from the IANA timezone database)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTZID` | **string**  |  |


[[go to top]](#icaltimezone)

---
### writeData
Write the component data to the Writer instance.


```php
public iCalTimezone::writeData(\SKien\iCal\Writer $oWriter, string $strTZID = '') : void

```
{@inheritDoc}

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oWriter` | **\SKien\iCal\Writer**  |  |
| `strTZID` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalComponent::writeData()](Class-iCalComponent#writedata)

[[go to top]](#icaltimezone)

---


## Inherited methods

### addAttendee
Adds further attendees to the item.


```php
public iCalComponent::addAttendee(string $strAttendee) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAttendee` | **string**  |  |


[[go to top]](#icaltimezone)

---
### addExcludeDate
Adds further date(s) to exclude from the recurrent list.


```php
public iCalComponent::addExcludeDate(int[] $aExdate, bool $bExcludeDay) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aExdate` | **int[]**  |  |
| `bExcludeDay` | **bool**  | if true, all timestamps of the day are axcluded |


[[go to top]](#icaltimezone)

---
### addRDate
Adds further RDate value(s) to the recurrent list.


```php
public iCalComponent::addRDate(int[] $aRDate) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aRDate` | **int[]**  |  |


[[go to top]](#icaltimezone)

---
### createAlarm
Creates and embed an alarm item.


```php
public iCalComponent::createAlarm() : \SKien\iCal\iCalAlarm

```
Although the RFC 5545 spec allows an component to include multiple VALARM's,
`iCalComponent` currently supports only one single VALARM per item. If an
item contains more than one VALARM at import the last one found is taken
and a WARNING ist generated in the log.


**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icaltimezone)

---
### createRecurrentItems
Creates all items resulting from a RRule and/or RDates.


```php
public iCalComponent::createRecurrentItems() : int

```



**Return Type:** *int*

count of created items

[[go to top]](#icaltimezone)

---
### getAlarm
Gets an embedded alarm component.


```php
public iCalComponent::getAlarm() : \SKien\iCal\iCalAlarm

```



**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icaltimezone)

---
### getAttendees



```php
public iCalComponent::getAttendees() : string[]

```



**Return Type:** *string[]*



[[go to top]](#icaltimezone)

---
### getCategories



```php
public iCalComponent::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getClassification



```php
public iCalComponent::getClassification() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getComment
Returns the comment.


```php
public iCalComponent::getComment() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getDescription



```php
public iCalComponent::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getDuration



```php
public iCalComponent::getDuration() : int

```



**Return Type:** *int*

Duration in seconds

[[go to top]](#icaltimezone)

---
### getEnd
Gets the end timestamp of the item.


```php
public iCalComponent::getEnd() : int

```
Since the 'end' is not available or not the same in the different components,
the base implementation returns alway `null`!


**Return Type:** *int*

unix timestamp

[[go to top]](#icaltimezone)

---
### getHtmlDescription



```php
public iCalComponent::getHtmlDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getLastModified



```php
public iCalComponent::getLastModified() : int

```



**Return Type:** *int*

unix timestamp the item been last modified.

[[go to top]](#icaltimezone)

---
### getLocation



```php
public iCalComponent::getLocation() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getPriority



```php
public iCalComponent::getPriority() : int

```



**Return Type:** *int*



[[go to top]](#icaltimezone)

---
### getRecurrentDates
Builds the list of recurrent dates.


```php
public iCalComponent::getRecurrentDates(bool $bIncludeStart = true) : int[]

```
Recurrent dates can be specified by the RRULE property and/or one or
more RDATE values. <br>
If neither an RRULE nor RDATEs are specified, the result contains the
property's start date. <br><br>

The final recurrence set is generated by gathering all of the start
DATE-TIME values generated by any of the specified "RRULE" and "RDATE"
properties, and then excluding any start DATE-TIME values specified
by "EXDATE" properties.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bIncludeStart` | **bool**  | if true, the startdate is included in the resulting list of recurrent dates |

**Return Type:** *int[]*

sorted array of UNIX timestamps

**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.5">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.5</a> 

[[go to top]](#icaltimezone)

---
### getRRule



```php
public iCalComponent::getRRule() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getStart



```php
public iCalComponent::getStart() : int

```



**Return Type:** *int*

unix timestamp

[[go to top]](#icaltimezone)

---
### getState



```php
public iCalComponent::getState() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getSubject



```php
public iCalComponent::getSubject() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getTransparency



```php
public iCalComponent::getTransparency() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### getUID



```php
public iCalComponent::getUID() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezone)

---
### hasHtmlDescription



```php
public iCalComponent::hasHtmlDescription() : bool

```



**Return Type:** *bool*



[[go to top]](#icaltimezone)

---
### hasRecurrentItems
Checks, if the item has further, recurrent siblings.


```php
public iCalComponent::hasRecurrentItems() : bool

```



**Return Type:** *bool*



[[go to top]](#icaltimezone)

---
### setAlarm
Creates an alarm with given properties and attach it to the item.


```php
public iCalComponent::setAlarm(int|string $trigger, string $strAction = iCalAlarm::DISPLAY, string $strRelated = 'START') : \SKien\iCal\iCalAlarm

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `trigger` | **int &#124; string**  |  |
| `strAction` | **string**  |  |
| `strRelated` | **string**  |  |

**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icaltimezone)

---
### setCategories
Set/add categories to the item.


```php
public iCalComponent::setCategories(string $strCategories) : void

```
The CATEGORIES property can contain multiple categories separated by comma and
can also be specified multiple times within an item.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCategories` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setClassification



```php
public iCalComponent::setClassification(string $strClassification) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClassification` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setComment
Sets a comment to this timezone instance.


```php
public iCalComponent::setComment(string $strComment) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComment` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setDescription



```php
public iCalComponent::setDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setDuration



```php
public iCalComponent::setDuration(int $iDuration) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDuration` | **int**  | Duration in seconds. |


[[go to top]](#icaltimezone)

---
### setExtProperty
Sets an extended property.


```php
public iCalComponent::setExtProperty(string $strName, string $strValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strValue` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalendar::defineXProperty()](Class-iCalendar#definexproperty)

[[go to top]](#icaltimezone)

---
### setHtmlDescription



```php
public iCalComponent::setHtmlDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setLastModified



```php
public iCalComponent::setLastModified(int|\DateTime|null $lastModified) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `lastModified` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime the item been last modified. |


[[go to top]](#icaltimezone)

---
### setLocation



```php
public iCalComponent::setLocation(string $strLocation) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLocation` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setOrganizer
Sets the organizer of the item.


```php
public iCalComponent::setOrganizer(string $strName, string $strEMail) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strEMail` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setPriority



```php
public iCalComponent::setPriority(int|string $priority) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `priority` | **int &#124; string**  |  |


[[go to top]](#icaltimezone)

---
### setRRule
Sets the RRULE definition.


```php
public iCalComponent::setRRule(string $strRRule) : void

```
The resulting recurrent dates can be computed in the `getRecurrentDates()`
method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRRule` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setStart



```php
public iCalComponent::setStart(int|\DateTime|null $start) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime of the items start. |


[[go to top]](#icaltimezone)

---
### setState



```php
public iCalComponent::setState(string $strState) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strState` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setSubject



```php
public iCalComponent::setSubject(string $strSubject) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSubject` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setTransparency



```php
public iCalComponent::setTransparency(string $strTrans) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTrans` | **string**  |  |


[[go to top]](#icaltimezone)

---
### setUID



```php
public iCalComponent::setUID(string $strUID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUID` | **string**  |  |


[[go to top]](#icaltimezone)

---
### validate
Validates a instance.


```php
public iCalComponent::validate() : void

```




[[go to top]](#icaltimezone)

---
### writeData
Write the item data to the Writer instance.


```php
public iCalComponent::writeData(\SKien\iCal\Writer $oWriter, string $strTZID = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oWriter` | **\SKien\iCal\Writer**  |  |
| `strTZID` | **string**  |  |


[[go to top]](#icaltimezone)

---

