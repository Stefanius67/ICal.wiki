<a name="icalcomponent"></a>
Full name:     **\SKien\iCal\iCalComponent**    
*This is an **abstract** class that cannot be instantiated directly*   

---

### Abstract baseclass for all iCal components.






## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="state_accepted">`STATE_ACCEPTED`|Values for the state|
|<a name="state_cancelled">`STATE_CANCELLED`||
|<a name="state_completed">`STATE_COMPLETED`||
|<a name="state_confirmed">`STATE_CONFIRMED`||
|<a name="state_declined">`STATE_DECLINED`||
|<a name="state_delegated">`STATE_DELEGATED`||
|<a name="state_in_process">`STATE_IN_PROCESS`||
|<a name="state_needs_action">`STATE_NEEDS_ACTION`||
|<a name="state_tentative">`STATE_TENTATIVE`||
|<a name="transp_opaque">`TRANSP_OPAQUE`|Values for the time transparency|
|<a name="transp_transparent">`TRANSP_TRANSPARENT`||
|<a name="class_public">`CLASS_PUBLIC`|Values for the classification|
|<a name="class_private">`CLASS_PRIVATE`||
|<a name="class_confidential">`CLASS_CONFIDENTIAL`||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) ||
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
public iCalComponent::__construct(string $strComponentName, \SKien\iCal\iCalendar $oICalendar)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComponentName` | **string**  |  |
| `oICalendar` | **\SKien\iCal\iCalendar**  |  |


[[go to top]](#icalcomponent)

---
### addAttendee
Adds further attendees to the item.


```php
public iCalComponent::addAttendee(string $strAttendee) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAttendee` | **string**  |  |


[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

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



[[go to top]](#icalcomponent)

---
### createRecurrentItems
Creates all items resulting from a RRule and/or RDates.


```php
public iCalComponent::createRecurrentItems() : int

```



**Return Type:** *int*

count of created items

[[go to top]](#icalcomponent)

---
### getAlarm
Gets an embedded alarm component.


```php
public iCalComponent::getAlarm() : \SKien\iCal\iCalAlarm

```



**Return Type:** *\SKien\iCal\iCalAlarm*



[[go to top]](#icalcomponent)

---
### getAttendees



```php
public iCalComponent::getAttendees() : string[]

```



**Return Type:** *string[]*



[[go to top]](#icalcomponent)

---
### getCategories



```php
public iCalComponent::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getClassification



```php
public iCalComponent::getClassification() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getComment
Returns the comment.


```php
public iCalComponent::getComment() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getDescription



```php
public iCalComponent::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getDuration



```php
public iCalComponent::getDuration() : int

```



**Return Type:** *int*

Duration in seconds

[[go to top]](#icalcomponent)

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

[[go to top]](#icalcomponent)

---
### getHtmlDescription



```php
public iCalComponent::getHtmlDescription() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getLastModified



```php
public iCalComponent::getLastModified() : int

```



**Return Type:** *int*

unix timestamp the item been last modified.

[[go to top]](#icalcomponent)

---
### getLocation



```php
public iCalComponent::getLocation() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getPriority



```php
public iCalComponent::getPriority() : int

```



**Return Type:** *int*



[[go to top]](#icalcomponent)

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

[[go to top]](#icalcomponent)

---
### getRRule



```php
public iCalComponent::getRRule() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getStart



```php
public iCalComponent::getStart() : int

```



**Return Type:** *int*

unix timestamp

[[go to top]](#icalcomponent)

---
### getState



```php
public iCalComponent::getState() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getSubject



```php
public iCalComponent::getSubject() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getTransparency



```php
public iCalComponent::getTransparency() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### getUID



```php
public iCalComponent::getUID() : string

```



**Return Type:** *string*



[[go to top]](#icalcomponent)

---
### hasHtmlDescription



```php
public iCalComponent::hasHtmlDescription() : bool

```



**Return Type:** *bool*



[[go to top]](#icalcomponent)

---
### hasRecurrentItems
Checks, if the item has further, recurrent siblings.


```php
public iCalComponent::hasRecurrentItems() : bool

```



**Return Type:** *bool*



[[go to top]](#icalcomponent)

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



[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

---
### setClassification



```php
public iCalComponent::setClassification(string $strClassification) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClassification` | **string**  |  |


[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

---
### setDescription



```php
public iCalComponent::setDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icalcomponent)

---
### setDuration



```php
public iCalComponent::setDuration(int $iDuration) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDuration` | **int**  | Duration in seconds. |


[[go to top]](#icalcomponent)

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

[[go to top]](#icalcomponent)

---
### setHtmlDescription



```php
public iCalComponent::setHtmlDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#icalcomponent)

---
### setLastModified



```php
public iCalComponent::setLastModified(int|\DateTime|null $lastModified) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `lastModified` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime the item been last modified. |


[[go to top]](#icalcomponent)

---
### setLocation



```php
public iCalComponent::setLocation(string $strLocation) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLocation` | **string**  |  |


[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

---
### setPriority



```php
public iCalComponent::setPriority(int|string $priority) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `priority` | **int &#124; string**  |  |


[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

---
### setStart



```php
public iCalComponent::setStart(int|\DateTime|null $start) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | **int &#124; \DateTime &#124; null**  | unix timestamp or DateTime of the items start. |


[[go to top]](#icalcomponent)

---
### setState



```php
public iCalComponent::setState(string $strState) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strState` | **string**  |  |


[[go to top]](#icalcomponent)

---
### setSubject



```php
public iCalComponent::setSubject(string $strSubject) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSubject` | **string**  |  |


[[go to top]](#icalcomponent)

---
### setTransparency



```php
public iCalComponent::setTransparency(string $strTrans) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTrans` | **string**  |  |


[[go to top]](#icalcomponent)

---
### setUID



```php
public iCalComponent::setUID(string $strUID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUID` | **string**  |  |


[[go to top]](#icalcomponent)

---
### validate
Validates a instance.


```php
public iCalComponent::validate() : void

```




[[go to top]](#icalcomponent)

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


[[go to top]](#icalcomponent)

---

