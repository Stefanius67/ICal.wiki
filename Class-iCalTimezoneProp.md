<a name="icaltimezoneprop"></a>
Full name:     **\SKien\iCal\iCalTimezoneProp**    
Parent class:    **[\SKien\iCal\iCalComponent](./Class-iCalComponent)**  

---

### Class representing an iCal timezone component that specifies daylight/standard time definitions.




**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.5">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.6.5</a> 
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="daylight">`DAYLIGHT`|Defines the changes for daylight time|
|<a name="standard">`STANDARD`|Defines the changes for standard time|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a instance of a iCalTimezoneProp property.|
| [getName](#getname) |Gets the name of this timezone property.|
| [getOffsetFrom](#getoffsetfrom) |Gets the time offset this timezone changes from.|
| [getOffsetTo](#getoffsetto) |Gets the time offset this timezone changes to.|
| [getType](#gettype) |Gets the type of this component.|
| [setName](#setname) |Sets the name of this timezone property.|
| [setOffsetFrom](#setoffsetfrom) |Sets the time offset this timezone changes from.|
| [setOffsetTo](#setoffsetto) |Sets the time offset this timezone changes to.|
| [setRDate](#setrdate) |Adds another RDate value to the list.|
| [setStart](#setstart) |Sets the start datetime for this property.|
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
Creates a instance of a iCalTimezoneProp property.


```php
public iCalTimezoneProp::__construct(\SKien\iCal\iCalTimezone $oTimezone, string $strType)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oTimezone` | **\SKien\iCal\iCalTimezone**  | parent timezone component |
| `strType` | **string**  | either iCalTimezoneProp::DAYLIGHT or iCalTimezoneProp::STANDARD |


[[go to top]](#icaltimezoneprop)

---
### getName
Gets the name of this timezone property.


```php
public iCalTimezoneProp::getName() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getOffsetFrom
Gets the time offset this timezone changes from.


```php
public iCalTimezoneProp::getOffsetFrom() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getOffsetTo
Gets the time offset this timezone changes to.


```php
public iCalTimezoneProp::getOffsetTo() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getType
Gets the type of this component.


```php
public iCalTimezoneProp::getType() : string

```



**Return Type:** *string*

iCalTimezoneProp::DAYLIGHT or iCalTimezoneProp::STANDARD

[[go to top]](#icaltimezoneprop)

---
### setName
Sets the name of this timezone property.


```php
public iCalTimezoneProp::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### setOffsetFrom
Sets the time offset this timezone changes from.


```php
public iCalTimezoneProp::setOffsetFrom(string|int $offsetFrom) : void

```
If an int value is passed, it is treated as seconds and converted to the
corresponding string offset, which can be appended to a DateTime string

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `offsetFrom` | **string &#124; int**  |  |


[[go to top]](#icaltimezoneprop)

---
### setOffsetTo
Sets the time offset this timezone changes to.


```php
public iCalTimezoneProp::setOffsetTo(string|int $offsetTo) : void

```
If an int value is passed, it is treated as seconds and converted to the
corresponding string offset, which can be appended to a DateTime string. <br>
If we are 'waiting' for this value, we have to adjust all already readed
dtStart/rDate/exDate values by this offset.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `offsetTo` | **string &#124; int**  |  |


**See Also:**
- [\SKien\iCal\iCalTimezoneProp::setStart()](Class-iCalTimezoneProp#setstart)

[[go to top]](#icaltimezoneprop)

---
### setRDate
Adds another RDate value to the list.


```php
public iCalTimezoneProp::setRDate(string|int $rdate) : void

```
Note: In the context of the timezone, this value MUST contain DATE-TIME(s)
without timezone-specifier. <br>
The same problem exists concerning the succession of 'RDate(s)' and
'offsetTo'. <br>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `rdate` | **string &#124; int**  |  |


**See Also:**
- [\SKien\iCal\iCalTimezoneProp::setStart()](Class-iCalTimezoneProp#setstart)
- [\SKien\iCal\iCalTimezoneProp::setOffsetTo()](Class-iCalTimezoneProp#setoffsetto)

[[go to top]](#icaltimezoneprop)

---
### setStart
Sets the start datetime for this property.


```php
public iCalTimezoneProp::setStart(string|int $start) : void

```
In case of  a string (usually from an import – the string is specified in local
time). <br>
Since the order in which the properties must be specified in this component is not
prescribed, there are two scenarios:  <br>
1. If the 'offsetTo' is already set, we simply append it to the string value and
   parse it into a timestamp.
2. If the 'offsetTo' is not set so far, we parse the value as UTC time and add the
   offset when it will be set.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | **string &#124; int**  |  |


[[go to top]](#icaltimezoneprop)

---
### writeData
Write the component data to the Writer instance.


```php
public iCalTimezoneProp::writeData(\SKien\iCal\Writer $oWriter, string $strTZID = '') : void

```
{@inheritDoc}

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oWriter` | **\SKien\iCal\Writer**  |  |
| `strTZID` | **string**  |  |


**See Also:**
- [\SKien\iCal\iCalComponent::writeData()](Class-iCalComponent#writedata)

[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

---
### createRecurrentItems
Creates all items resulting from a RRule and/or RDates.


```php
public iCalComponent::createRecurrentItems() : int

```



**Return Type:** *int*

count of created items

[[go to top]](#icaltimezoneprop)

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



[[go to top]](#icaltimezoneprop)

---
### getAlarm
Gets an embedded alarm component.


```php
public iCalComponent::getAlarm() : \SKien\iCal\iCalAlarm

```



**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icaltimezoneprop)

---
### getAttendees
Gets the attendees of the item.


```php
public iCalComponent::getAttendees() : string[]

```



**Return Type:** *string[]*



[[go to top]](#icaltimezoneprop)

---
### getCategories
Gets the categories of the item.


```php
public iCalComponent::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getClassification
Gets the classification of the item.


```php
public iCalComponent::getClassification() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getComment
Returns the comment of the item.


```php
public iCalComponent::getComment() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getDescription
Gets the description as plain text.


```php
public iCalComponent::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getDuration
Gets the duration of the item in seconds.


```php
public iCalComponent::getDuration() : int

```



**Return Type:** *int*

Duration in seconds

[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

---
### getHtmlDescription
Gets the HTML description of the item.


```php
public iCalComponent::getHtmlDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getLastModified
Gets the last modified timestamp of the item.


```php
public iCalComponent::getLastModified() : int

```



**Return Type:** *int*

unix timestamp the item been last modified.

[[go to top]](#icaltimezoneprop)

---
### getLocation
Gets the location of the item.


```php
public iCalComponent::getLocation() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getPriority
Gets the priority of the item.


```php
public iCalComponent::getPriority() : int

```



**Return Type:** *int*



[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

---
### getRRule
Gets the RRULE definition.


```php
public iCalComponent::getRRule() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getStart
Gets the start timestamp of the item.


```php
public iCalComponent::getStart() : int

```



**Return Type:** *int*

unix timestamp

[[go to top]](#icaltimezoneprop)

---
### getState
Gets the state of the item.


```php
public iCalComponent::getState() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getSubject
Gets the subject of the item.


```php
public iCalComponent::getSubject() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getTransparency
Gets the transparency of the item.


```php
public iCalComponent::getTransparency() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getUID
Gets the unique ID of this item.


```php
public iCalComponent::getUID() : string

```



**Return Type:** *string*

empty string if no UID is set

[[go to top]](#icaltimezoneprop)

---
### hasHtmlDescription
Checks, if a HTML description of the item is available.


```php
public iCalComponent::hasHtmlDescription() : bool

```



**Return Type:** *bool*



[[go to top]](#icaltimezoneprop)

---
### hasRecurrentItems
Checks, if the item has further, recurrent siblings.


```php
public iCalComponent::hasRecurrentItems() : bool

```



**Return Type:** *bool*



[[go to top]](#icaltimezoneprop)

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



[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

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

[[go to top]](#icaltimezoneprop)

---
### validate
Validates a instance.


```php
public iCalComponent::validate() : void

```
The basic implementation does nothing, but since validation is not strictly
necessary in an extending class either, this method is not declared as abstract!



[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

---

