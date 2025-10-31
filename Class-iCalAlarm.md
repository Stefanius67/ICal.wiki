<a name="icalalarm"></a>
Full name:     **\SKien\iCal\iCalAlarm**    
Parent class:    **[\SKien\iCal\iCalComponent](./Class-iCalComponent)**  

---

### Class representing an alarm component from an iCalendar (VALARM)

An alarm can be set to notify the user.
You can configure:
<ul><li>
  The action to be performed (display, audio signal, email)
</li><li>
  The time
</li><li>
  An interval and a number of possible repetitions
</li></ul>

An instance of an alarm component must only appear within either a "VEVENT" or
"VTODO" calendar component.

In most cases, the time at which an alarm notification should be triggered is set
in relation to the start or end time of the embedded element. However, it is also
possible to set an absolute time independent of the parent element. It should be
noted that this can lead to undesirable effects with recurring elements.

> When configuring a 'VALARM', it should always be noted that the real triggered
> action depends on both the processing application program and the capabilities
> of the device on which the data is processed.


**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.6">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.6</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="audio">`AUDIO`|Audio notification at trigger time|
|<a name="display">`DISPLAY`|Visual notification at trigger time|
|<a name="email">`EMAIL`|E-Mail notification at trigger time|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a new VALARM.|
| [fetchData](#fetchdata) |Returns an event as associative array.|
| [getAction](#getaction) |Gets the action to perform at the alarms trigger time.|
| [getRepeatCount](#getrepeatcount) |Gets the repeat count.|
| [getRepeatInterval](#getrepeatinterval) |Gets the repeat interval time.|
| [getTriggerFrom](#gettriggerfrom) |Gets the trigger related to the event start/end.|
| [getTriggerTime](#gettriggertime) |Returns the absolute trigger timestamp if set.|
| [relatesTo](#relatesto) |Reference point of the trigger.|
| [setAction](#setaction) |Sets the action to perform at the alarms trigger time.|
| [setRepeatCount](#setrepeatcount) |Sets the repeat count.|
| [setRepeatInterval](#setrepeatinterval) |Sets the repeat interval time.|
| [setTrigger](#settrigger) |Sets the trigger as ISO 8601 duration string related to start/end of the event.|
| [setTriggerFrom](#settriggerfrom) |Sets the trigger in seconds related to start/end of the event.|
| [setTriggerTime](#settriggertime) |Sets the trigger as absolute timestamp.|
| [validate](#validate) |Validates an instance.|
| [writeData](#writedata) |Write the component data to the Writer instance.|
|**Inherited methods**| |
| [addAttendee](#addattendee) |Adds further attendees to the item.|
| [addExcludeDate](#addexcludedate) |Adds further date(s) to exclude from the recurrent list.|
| [addRDate](#addrdate) |Adds further RDate value(s) for recurrent items.|
| [createAlarm](#createalarm) |Creates and embed an alarm item.|
| [createRecurrentItems](#createrecurrentitems) |Creates all items resulting from a RRule and/or RDates.|
| [fetchData](#fetchdata) |Returns an event as associative array.|
| [getAlarm](#getalarm) |Gets an embedded alarm component.|
| [getAttendees](#getattendees) |Gets the attendees of the item.|
| [getCategories](#getcategories) |Gets the categories of the item.|
| [getClassification](#getclassification) |Gets the classification of the item.|
| [getComment](#getcomment) |Returns the comment of the item.|
| [getDescription](#getdescription) |Gets the description as plain text.|
| [getDuration](#getduration) |Gets the duration of the item in seconds.|
| [getEnd](#getend) |Gets the end timestamp of the item.|
| [getHtmlDescription](#gethtmldescription) |Gets the HTML description of the item.|
| [getLastModified](#getlastmodified) |Gets the last modified timestamp of the item.|
| [getLocation](#getlocation) |Gets the location of the item.|
| [getPriority](#getpriority) |Gets the priority of the item.|
| [getRecurrentDates](#getrecurrentdates) |Builds the list of recurrent dates.|
| [getRRule](#getrrule) |Gets the RRULE definition.|
| [getStart](#getstart) |Gets the start timestamp of the item.|
| [getState](#getstate) |Gets the state of the item.|
| [getSubject](#getsubject) |Gets the subject of the item.|
| [getTransparency](#gettransparency) |Gets the transparency of the item.|
| [getUID](#getuid) |Gets the unique ID of this item.|
| [hasHtmlDescription](#hashtmldescription) |Checks, if a HTML description of the item is available.|
| [hasRecurrentItems](#hasrecurrentitems) |Checks, if the item has further, recurrent siblings.|
| [setAlarm](#setalarm) |Creates an alarm with given properties and attach it to the item.|
| [setCategories](#setcategories) |Set/add categories to the item.|
| [setClassification](#setclassification) |Sets the classification of the item.|
| [setComment](#setcomment) |Sets a comment of the item.|
| [setDescription](#setdescription) |Sets the description of the item.|
| [setDuration](#setduration) |Sets the duration of the item in seconds.|
| [setExtProperty](#setextproperty) |Sets an extended property.|
| [setHtmlDescription](#sethtmldescription) |Sets the HTML description of the item.|
| [setLastModified](#setlastmodified) |Sets the last modified timestamp of the item.|
| [setLocation](#setlocation) |Sets the location of the item.|
| [setOrganizer](#setorganizer) |Sets the organizer of the item.|
| [setPriority](#setpriority) |Sets the priority of the item.|
| [setRRule](#setrrule) |Sets the RRULE definition.|
| [setStart](#setstart) |Sets the start timestamp of the item.|
| [setState](#setstate) |Sets the state of the item.|
| [setSubject](#setsubject) |Sets the subject of the item.|
| [setTransparency](#settransparency) |Sets the transparency of the item.|
| [setUID](#setuid) |Sets the unique ID for this item.|
| [validate](#validate) |Validates a instance.|
| [writeData](#writedata) |Write the item data to the Writer instance.|

## Methods

### __construct
Creates a new VALARM.


```php
public iCalAlarm::__construct(\SKien\iCal\iCalAlarmParentInterface $oParent)
```
The item (VEVENT or VTODO), the new alarm must be passed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oParent` | **\SKien\iCal\iCalAlarmParentInterface**  | item, this alarm is embedded in. |


[[go to top]](#icalalarm)

---
### fetchData
Returns an event as associative array.


```php
public iCalAlarm::fetchData() : array<string,mixed>

```
{@inheritDoc}


**Return Type:** *array&lt;string,mixed&gt;*



**See Also:**
- [\SKien\iCal\iCalComponent::fetchData()](Class-iCalComponent#fetchdata)

[[go to top]](#icalalarm)

---
### getAction
Gets the action to perform at the alarms trigger time.


```php
public iCalAlarm::getAction() : string

```



**Return Type:** *string*

Action ('AUDIO', 'DISPLAY' or 'EMAIL')

**See Also:**
- [\SKien\iCal\iCalAlarm::setAction](Class-iCalAlarm#setaction)

[[go to top]](#icalalarm)

---
### getRepeatCount
Gets the repeat count.


```php
public iCalAlarm::getRepeatCount() : int

```



**Return Type:** *int*



[[go to top]](#icalalarm)

---
### getRepeatInterval
Gets the repeat interval time.


```php
public iCalAlarm::getRepeatInterval() : int

```



**Return Type:** *int*

repeat interval in seconds

**See Also:**
- [\SKien\iCal\iCalAlarm::setRepeatInterval()](Class-iCalAlarm#setrepeatinterval)

[[go to top]](#icalalarm)

---
### getTriggerFrom
Gets the trigger related to the event start/end.


```php
public iCalAlarm::getTriggerFrom(string& $strRelated) : int|null

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRelated` | **string**  *(Ref.)*  | reference param! |

**Return Type:** *int|null*



[[go to top]](#icalalarm)

---
### getTriggerTime
Returns the absolute trigger timestamp if set.


```php
public iCalAlarm::getTriggerTime() : int

```



**Return Type:** *int*

unix timestamp of the alarm trigger

[[go to top]](#icalalarm)

---
### relatesTo
Reference point of the trigger.


```php
public iCalAlarm::relatesTo() : string

```



**Return Type:** *string*

'START' or 'END'

[[go to top]](#icalalarm)

---
### setAction
Sets the action to perform at the alarms trigger time.


```php
public iCalAlarm::setAction(string $strAction) : void

```
It's on the agent if and how to perform the action at designated time.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAction` | **string**  | Action ('AUDIO', 'DISPLAY' or 'EMAIL') |


[[go to top]](#icalalarm)

---
### setRepeatCount
Sets the repeat count.


```php
public iCalAlarm::setRepeatCount(int $iRepeatCount) : void

```
This  is the count, how often the alarm will be repeated until it has
been conformed by the user.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iRepeatCount` | **int**  |  |


[[go to top]](#icalalarm)

---
### setRepeatInterval
Sets the repeat interval time.


```php
public iCalAlarm::setRepeatInterval(int|string $repeatInterval) : void

```
This interval allows to set the alarm to be repeated after the specified
time. <br>
The interval can be passed as integer (in seconds) or as a ISO 8601
duration string.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `repeatInterval` | **int &#124; string**  |  |


**See Also:**
- <a target="_blank" href="https://en.wikipedia.org/wiki/ISO_8601#Durations">https://en.wikipedia.org/wiki/ISO_8601#Durations</a> 

[[go to top]](#icalalarm)

---
### setTrigger
Sets the trigger as ISO 8601 duration string related to start/end of the event.


```php
public iCalAlarm::setTrigger(string $strTrigger, string $strRelated = 'START') : void

```
A negative value (a `-` character before the complete string / f.i. `-PT15M`
15 min **before**...) indicates a time before the specified reference point.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTrigger` | **string**  | trigger as ISO 8601 duration |
| `strRelated` | **string**  | trigger relates to ('START' or 'END'; default: 'START') |


**See Also:**
- <a target="_blank" href="https://en.wikipedia.org/wiki/ISO_8601#Durations">https://en.wikipedia.org/wiki/ISO_8601#Durations</a> 

[[go to top]](#icalalarm)

---
### setTriggerFrom
Sets the trigger in seconds related to start/end of the event.


```php
public iCalAlarm::setTriggerFrom(int $iTrigger, string $strRelated = 'START') : void

```
A negative value indicates a trigger time **before** the specified reference
point.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iTrigger` | **int**  | seconds related to the specified reference |
| `strRelated` | **string**  | trigger relates to ('START' or 'END'; default: 'START') |


[[go to top]](#icalalarm)

---
### setTriggerTime
Sets the trigger as absolute timestamp.


```php
public iCalAlarm::setTriggerTime(int|\DateTime $trigger) : void

```
The absolute trigger is independent from any sttings of the embedding item.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `trigger` | **int &#124; \DateTime**  |  |


[[go to top]](#icalalarm)

---
### validate
Validates an instance.


```php
public iCalAlarm::validate() : void

```
This method should be called from the parent as last call within its own
`validate()` method after all informations verified that may be needed
to callculate the trigger time!



[[go to top]](#icalalarm)

---
### writeData
Write the component data to the Writer instance.


```php
public iCalAlarm::writeData(\SKien\iCal\Writer $oWriter, string $strTZID = '') : void

```
{@inheritDoc}

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oWriter` | **\SKien\iCal\Writer**  |  |
| `strTZID` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalComponent::writeData()](Class-iCalComponent#writedata)

[[go to top]](#icalalarm)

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


[[go to top]](#icalalarm)

---
### addExcludeDate
Adds further date(s) to exclude from the recurrent list.


```php
public iCalComponent::addExcludeDate(int[] $aExdate, bool $bExcludeDay) : void

```
Note that it makes a difference whether an exclude value have to be treated as
full timestamp or as simple date value! In case of a full timestamp, recurrent
datetimes are only excluded, if they exactly match this timestamp. In case of
a simple date (without hour, minute, second) it means that all timestamps
resulting from the recurrence rule and falls in this date will be excluded (f.i.:
if set an eclude dtae '2025-10-24', all timestamps of this date independent of
the time component will be excluded - '2025-10-24 14:00:00', '2025-10-24 14:30:00',
...). If the excludedate should be treated as full timestamp, only the exact
timestamp '2025-10-24 00:00:00' will be excluded!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aExdate` | **int[]**  |  |
| `bExcludeDay` | **bool**  | if true, all timestamps of the day are excluded |


[[go to top]](#icalalarm)

---
### addRDate
Adds further RDate value(s) for recurrent items.


```php
public iCalComponent::addRDate(int[] $aRDate) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aRDate` | **int[]**  |  |


[[go to top]](#icalalarm)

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



**See Also:**
- [\SKien\iCal\iCalAlarm](Class-iCalAlarm)

[[go to top]](#icalalarm)

---
### createRecurrentItems
Creates all items resulting from a RRule and/or RDates.


```php
public iCalComponent::createRecurrentItems() : int

```



**Return Type:** *int*

count of created items

[[go to top]](#icalalarm)

---
### fetchData
Returns an event as associative array.


```php
public iCalComponent::fetchData() : array<string,mixed>

```
For a fast access to all properties, this method returns an 'DB-record like'
associative array with all values of the event. <br>
> **Note:** <br>
> The string values of the date and/or time properties representing the  <br>
> respective unix timestamp using the current set PHP timezone!       <br>


**Return Type:** *array&lt;string,mixed&gt;*



[[go to top]](#icalalarm)

---
### getAlarm
Gets an embedded alarm component.


```php
public iCalComponent::getAlarm() : \SKien\iCal\iCalAlarm

```



**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icalalarm)

---
### getAttendees
Gets the attendees of the item.


```php
public iCalComponent::getAttendees() : string[]

```



**Return Type:** *string[]*



[[go to top]](#icalalarm)

---
### getCategories
Gets the categories of the item.


```php
public iCalComponent::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getClassification
Gets the classification of the item.


```php
public iCalComponent::getClassification() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getComment
Returns the comment of the item.


```php
public iCalComponent::getComment() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getDescription
Gets the description as plain text.


```php
public iCalComponent::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getDuration
Gets the duration of the item in seconds.


```php
public iCalComponent::getDuration() : int

```



**Return Type:** *int*

Duration in seconds

[[go to top]](#icalalarm)

---
### getEnd
Gets the end timestamp of the item.


```php
public iCalComponent::getEnd() : int

```
Since the 'end' is not available or not the same in the different components,
the base implementation returns always `null`!


**Return Type:** *int*

unix timestamp

[[go to top]](#icalalarm)

---
### getHtmlDescription
Gets the HTML description of the item.


```php
public iCalComponent::getHtmlDescription() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getLastModified
Gets the last modified timestamp of the item.


```php
public iCalComponent::getLastModified() : int

```



**Return Type:** *int*

unix timestamp the item been last modified.

[[go to top]](#icalalarm)

---
### getLocation
Gets the location of the item.


```php
public iCalComponent::getLocation() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getPriority
Gets the priority of the item.


```php
public iCalComponent::getPriority() : int

```



**Return Type:** *int*



[[go to top]](#icalalarm)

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

[[go to top]](#icalalarm)

---
### getRRule
Gets the RRULE definition.


```php
public iCalComponent::getRRule() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getStart
Gets the start timestamp of the item.


```php
public iCalComponent::getStart() : int

```



**Return Type:** *int*

unix timestamp

[[go to top]](#icalalarm)

---
### getState
Gets the state of the item.


```php
public iCalComponent::getState() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getSubject
Gets the subject of the item.


```php
public iCalComponent::getSubject() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getTransparency
Gets the transparency of the item.


```php
public iCalComponent::getTransparency() : string

```



**Return Type:** *string*



[[go to top]](#icalalarm)

---
### getUID
Gets the unique ID of this item.


```php
public iCalComponent::getUID() : string

```



**Return Type:** *string*

empty string if no UID is set

[[go to top]](#icalalarm)

---
### hasHtmlDescription
Checks, if a HTML description of the item is available.


```php
public iCalComponent::hasHtmlDescription() : bool

```



**Return Type:** *bool*



[[go to top]](#icalalarm)

---
### hasRecurrentItems
Checks, if the item has further, recurrent siblings.


```php
public iCalComponent::hasRecurrentItems() : bool

```



**Return Type:** *bool*



[[go to top]](#icalalarm)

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



[[go to top]](#icalalarm)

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


[[go to top]](#icalalarm)

---
### setClassification
Sets the classification of the item.


```php
public iCalComponent::setClassification(string $strClassification) : void

```
Use one of the class constants `CLASS_PUBLIC`, `CLASS_PRIVATE` or `CLASS_CONFIDENTIAL`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClassification` | **string**  |  |


[[go to top]](#icalalarm)

---
### setComment
Sets a comment of the item.


```php
public iCalComponent::setComment(string $strComment) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComment` | **string**  |  |


[[go to top]](#icalalarm)

---
### setDescription
Sets the description of the item.


```php
public iCalComponent::setDescription(string $strDescription) : void

```
The description SHOULD be plain text. If formatted text is available, use the
HTML description property. When the data is written to the iCalendar file, the
`Writer` class correctly assigns plain and formatted text, or generates them
automatically if necessary.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalComponent::setHtmlDescription()](Class-iCalComponent#sethtmldescription)
- [\SKien\iCal\Writer::addDescription()](Class-Writer#adddescription)

[[go to top]](#icalalarm)

---
### setDuration
Sets the duration of the item in seconds.


```php
public iCalComponent::setDuration(int $iDuration) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDuration` | **int**  | Duration in seconds. |


[[go to top]](#icalalarm)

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

[[go to top]](#icalalarm)

---
### setHtmlDescription
Sets the HTML description of the item.


```php
public iCalComponent::setHtmlDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalComponent::setDescription()](Class-iCalComponent#setdescription)
- [\SKien\iCal\Writer::addDescription()](Class-Writer#adddescription)

[[go to top]](#icalalarm)

---
### setLastModified
Sets the last modified timestamp of the item.


```php
public iCalComponent::setLastModified(int|\DateTime|null $lastModified) : void

```
The value can be passed as uinx timestamp or a DateTime instance.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `lastModified` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime the item been last modified. |


[[go to top]](#icalalarm)

---
### setLocation
Sets the location of the item.


```php
public iCalComponent::setLocation(string $strLocation) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLocation` | **string**  |  |


[[go to top]](#icalalarm)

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


[[go to top]](#icalalarm)

---
### setPriority
Sets the priority of the item.


```php
public iCalComponent::setPriority(int|string $priority) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `priority` | **int &#124; string**  |  |


[[go to top]](#icalalarm)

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


[[go to top]](#icalalarm)

---
### setStart
Sets the start timestamp of the item.


```php
public iCalComponent::setStart(int|\DateTime|null $start) : void

```
The value can either be a unix timestamp or a DateTime instance.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime of the items start. |


[[go to top]](#icalalarm)

---
### setState
Sets the state of the item.


```php
public iCalComponent::setState(string $strState) : void

```
Dependent on the component, different states are possible. Use the appropriate
class constants `iCalEvent::STAT_EVENT_...`, `iCalToDo::STAT_TODO_...`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strState` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.1.11">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.1.11</a> 

[[go to top]](#icalalarm)

---
### setSubject
Sets the subject of the item.


```php
public iCalComponent::setSubject(string $strSubject) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSubject` | **string**  |  |


[[go to top]](#icalalarm)

---
### setTransparency
Sets the transparency of the item.


```php
public iCalComponent::setTransparency(string $strTrans) : void

```
Use one of the class constants `TRANSP_OPAQUE` or `TRANSP_TRANSPARENT`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTrans` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.2.7">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.2.7</a> 

[[go to top]](#icalalarm)

---
### setUID
Sets the unique ID for this item.


```php
public iCalComponent::setUID(string $strUID) : void

```
Each entry in an "iCalendar" must be identified by a persistent, globally unique
identifier. <br>
Within an application system, each element (each data record) typically has a
unique ID or identifier. This ID should (must) also be unique across applications
to ensure that an element can always be uniquely named or referenced when exchanging
data. <br>
> A proven approach would therefore be to simply extend the existing, unique ID
> from the local system with your own domain to create a UUID. This also makes
> reverse mapping significantly easier.
If no UID is set, internaly an 'pseudo' UUID is generated during export.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUID` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalHelper::createUID](Class-iCalHelper#createuid)
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.4.7">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.4.7</a> 

[[go to top]](#icalalarm)

---
### validate
Validates a instance.


```php
public iCalComponent::validate() : void

```
The basic implementation does nothing, but since validation is not strictly
necessary in an extending class either, this method is not declared as abstract!



[[go to top]](#icalalarm)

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


[[go to top]](#icalalarm)

---

