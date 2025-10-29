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
|<a name="daylight">`DAYLIGHT`||
|<a name="standard">`STANDARD`||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a instance of a iCalTimezoneProp property.|
| [getName](#getname) ||
| [getOffsetFrom](#getoffsetfrom) ||
| [getOffsetTo](#getoffsetto) ||
| [getType](#gettype) ||
| [setName](#setname) ||
| [setOffsetFrom](#setoffsetfrom) |Sets the time offset this timezone changes from.|
| [setOffsetTo](#setoffsetto) |Sets the time offset this timezone changes to.|
| [setRDate](#setrdate) |Adds another RDate value to the list.|
| [setStart](#setstart) |Sets the start datetime for this property.|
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
Creates a instance of a iCalTimezoneProp property.


```php
public iCalTimezoneProp::__construct(\SKien\iCal\iCalTimezone $oTimezone, string $strType)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oTimezone` | **\SKien\iCal\iCalTimezone**  |  |
| `strType` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### getName



```php
public iCalTimezoneProp::getName() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getOffsetFrom



```php
public iCalTimezoneProp::getOffsetFrom() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getOffsetTo



```php
public iCalTimezoneProp::getOffsetTo() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getType



```php
public iCalTimezoneProp::getType() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### setName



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


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aExdate` | **int[]**  |  |
| `bExcludeDay` | **bool**  | if true, all timestamps of the day are axcluded |


[[go to top]](#icaltimezoneprop)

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
### getAlarm
Gets an embedded alarm component.


```php
public iCalComponent::getAlarm() : \SKien\iCal\iCalAlarm

```



**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icaltimezoneprop)

---
### getAttendees



```php
public iCalComponent::getAttendees() : string[]

```



**Return Type:** *string[]*



[[go to top]](#icaltimezoneprop)

---
### getCategories



```php
public iCalComponent::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getClassification



```php
public iCalComponent::getClassification() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getComment
Returns the comment.


```php
public iCalComponent::getComment() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getDescription



```php
public iCalComponent::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getDuration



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
the base implementation returns alway `null`!


**Return Type:** *int*

unix timestamp

[[go to top]](#icaltimezoneprop)

---
### getHtmlDescription



```php
public iCalComponent::getHtmlDescription() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getLastModified



```php
public iCalComponent::getLastModified() : int

```



**Return Type:** *int*

unix timestamp the item been last modified.

[[go to top]](#icaltimezoneprop)

---
### getLocation



```php
public iCalComponent::getLocation() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getPriority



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



```php
public iCalComponent::getRRule() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getStart



```php
public iCalComponent::getStart() : int

```



**Return Type:** *int*

unix timestamp

[[go to top]](#icaltimezoneprop)

---
### getState



```php
public iCalComponent::getState() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getSubject



```php
public iCalComponent::getSubject() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getTransparency



```php
public iCalComponent::getTransparency() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### getUID



```php
public iCalComponent::getUID() : string

```



**Return Type:** *string*



[[go to top]](#icaltimezoneprop)

---
### hasHtmlDescription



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



```php
public iCalComponent::setClassification(string $strClassification) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClassification` | **string**  |  |


[[go to top]](#icaltimezoneprop)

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


[[go to top]](#icaltimezoneprop)

---
### setDescription



```php
public iCalComponent::setDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### setDuration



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



```php
public iCalComponent::setHtmlDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### setLastModified



```php
public iCalComponent::setLastModified(int|\DateTime|null $lastModified) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `lastModified` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime the item been last modified. |


[[go to top]](#icaltimezoneprop)

---
### setLocation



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



```php
public iCalComponent::setStart(int|\DateTime|null $start) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime of the items start. |


[[go to top]](#icaltimezoneprop)

---
### setState



```php
public iCalComponent::setState(string $strState) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strState` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### setSubject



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



```php
public iCalComponent::setTransparency(string $strTrans) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTrans` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### setUID



```php
public iCalComponent::setUID(string $strUID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUID` | **string**  |  |


[[go to top]](#icaltimezoneprop)

---
### validate
Validates a instance.


```php
public iCalComponent::validate() : void

```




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

