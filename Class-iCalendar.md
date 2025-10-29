<a name="icalendar"></a>
Full name:     **\SKien\iCal\iCalendar**    
Implements:    **\Psr\Log\LoggerAwareInterface**  

---

### Class to create or read calendar data in the `iCal` format.

<a href="https://www.rfc-editor.org/rfc/rfc5545.html">RFC-5545: Internet Calendaring and Scheduling Core Object Specification (iCalendar)</a> <br>
<a href="https://www.rfc-editor.org/rfc/rfc7986.html">RFC-7986: New Properties for iCalendar</a>

> Note: The timezone handling when reading is different from that when creating
> iCalendar files.
> This is because the time zones used by iCalendar files do not match the PHP time zones
> (which are based on the time zone identifiers published in the IANA time zone database).

1. When generating a calendar, the (PHP) timezone that is set when the iCalender instance is
   created is generally used. An iCal TIMEZONE component with the same name is automatically
   inserted.

2. When reading a calendar, the timezone definitions contained in the file are taken
   into account, and all datetime values ​​are saved as UNIX timestamps. Since these
   values ​​are generally UTC-based, it is up to the processing code to decide which
   time zone to use to display the data.

## currently supported options <br>
- createRecurrentItems, import   (bool, default: true)   <br>
  creates the resulting events/todos at import for contained recurrent items     <br>
- logTimezoneOffsetList, import  (bool, default: false)  <br>
  creates an 'INFO' logentry containing the found and computed TIMEZONE offsetlist(s)    <br>
- removeHtmlBody, import         (bool, default: true)   <br>
  removes surounding html body from HTML descriptions    <br>
- autoCreateHTML, export         (bool, default true)    <br>
  create a rudimental HTML description

<a href="https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxcical/74d3bf60-f30d-4fca-84d3-cfd04da8e627">
Additional Information according to MS extensions to the specs</a>

<a href="https://icalendar.org/">Official Homepage of iCalendar.org</>






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create the header info of the iCal file.|
| [addItem](#additem) ||
| [addTimezone](#addtimezone) |Adds the given timezone object to the calendar.|
| [createEvent](#createevent) |Creates a new event.|
| [createToDo](#createtodo) |Creates a new to-do item.|
| [defineXProperty](#definexproperty) |Defines a additional extened property (X-...).|
| [forceInspectorOpen](#forceinspectoropen) |If set, this forces the opening inspector to open the event rather than directly import it.|
| [getCalcTimezone](#getcalctimezone) |Gets the timezone that is needed for some timeoffset calculations.|
| [getEncoding](#getencoding) |Get the encoding currently set.|
| [getEvents](#getevents) |Return readed events.|
| [getItems](#getitems) |Return readed items.|
| [getLogCount](#getlogcount) |Gets the count of log entries for each log level.|
| [getOption](#getoption) |Gets the requested option.|
| [getTimezone](#gettimezone) ||
| [getTimezonePHP](#gettimezonephp) |Gets the (PHP) timezone we are working in.|
| [getToDos](#gettodos) |Return readed todos.|
| [getXProperty](#getxproperty) |Gets the var name for a X property.|
| [log](#log) |Create a new log entry.|
| [read](#read) |Reads the given file using an iCalReader instance.|
| [setCalcTimezone](#setcalctimezone) |Sets the timezone that is needed for some timeoffset calculations.|
| [setEncoding](#setencoding) |Set the encoding for the file.|
| [setLogger](#setlogger) |Sets a PSR3 logger instance on the object.|
| [setName](#setname) |Sets the name of the calendar.|
| [write](#write) |Write iCalendar to file.|
| [writeData](#writedata) |Writes the data for current informations.|

## Methods

### __construct
Create the header info of the iCal file.


```php
public iCalendar::__construct(string $strName = 'iCalendar', array<string,mixed> $aOptions = [])
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `aOptions` | **array<string,mixed>**  |  |


[[go to top]](#icalendar)

---
### addItem



```php
public iCalendar::addItem(\SKien\iCal\iCalComponent $oItem) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oItem` | **\SKien\iCal\iCalComponent**  |  |


[[go to top]](#icalendar)

---
### addTimezone
Adds the given timezone object to the calendar.


```php
public iCalendar::addTimezone(\SKien\iCal\iCalTimezone $oTimezone) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oTimezone` | **\SKien\iCal\iCalTimezone**  |  |


[[go to top]](#icalendar)

---
### createEvent
Creates a new event.


```php
public iCalendar::createEvent() : \SKien\iCal\iCalEvent

```



**Return Type:** *\SKien\iCal\iCalEvent*



[[go to top]](#icalendar)

---
### createToDo
Creates a new to-do item.


```php
public iCalendar::createToDo() : \SKien\iCal\iCalToDo

```



**Return Type:** *\SKien\iCal\iCalToDo*



[[go to top]](#icalendar)

---
### defineXProperty
Defines a additional extened property (X-...).


```php
public iCalendar::defineXProperty(string $strComponent, string $strName, string $strVar) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComponent` | **string**  |  |
| `strName` | **string**  |  |
| `strVar` | **string**  |  |


[[go to top]](#icalendar)

---
### forceInspectorOpen
If set, this forces the opening inspector to open the event rather than directly import it.


```php
public iCalendar::forceInspectorOpen(bool $bForceopen = true) : void

```
This is a MS extension that only make sense, if the file to create only contains
only one single event!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bForceopen` | **bool**  |  |


[[go to top]](#icalendar)

---
### getCalcTimezone
Gets the timezone that is needed for some timeoffset calculations.


```php
public iCalendar::getCalcTimezone() : \SKien\iCal\iCalTimezone

```



**Return Type:** *\SKien\iCal\iCalTimezone*



[[go to top]](#icalendar)

---
### getEncoding
Get the encoding currently set.


```php
public iCalendar::getEncoding() : string

```



**Return Type:** *string*



[[go to top]](#icalendar)

---
### getEvents
Return readed events.


```php
public iCalendar::getEvents() : \SKien\iCal\iCalEvent[]

```



**Return Type:** *\SKien\iCal\iCalEvent[]*



[[go to top]](#icalendar)

---
### getItems
Return readed items.


```php
public iCalendar::getItems() : \SKien\iCal\iCalComponent[]

```



**Return Type:** *\SKien\iCal\iCalComponent[]*



[[go to top]](#icalendar)

---
### getLogCount
Gets the count of log entries for each log level.


```php
public iCalendar::getLogCount() : array<string,int>

```



**Return Type:** *array&lt;string,int&gt;*



[[go to top]](#icalendar)

---
### getOption
Gets the requested option.


```php
public iCalendar::getOption(string $strName, mixed $default = null) : mixed

```
Returns the given defaultvlaue, if the requested option ist not set.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `default` | **mixed**  |  |

**Return Type:** *mixed*



[[go to top]](#icalendar)

---
### getTimezone



```php
public iCalendar::getTimezone(string $strTZID) : \SKien\iCal\iCalTimezone

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTZID` | **string**  |  |

**Return Type:** *\SKien\iCal\iCalTimezone*



[[go to top]](#icalendar)

---
### getTimezonePHP
Gets the (PHP) timezone we are working in.


```php
public iCalendar::getTimezonePHP() : string

```



**Return Type:** *string*



[[go to top]](#icalendar)

---
### getToDos
Return readed todos.


```php
public iCalendar::getToDos() : \SKien\iCal\iCalToDo[]

```



**Return Type:** *\SKien\iCal\iCalToDo[]*



[[go to top]](#icalendar)

---
### getXProperty
Gets the var name for a X property.


```php
public iCalendar::getXProperty(string $strComponent, string $strName) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComponent` | **string**  |  |
| `strName` | **string**  |  |

**Return Type:** *string*



[[go to top]](#icalendar)

---
### log
Create a new log entry.


```php
public iCalendar::log(string $strLevel, string $strMessage, array<string,mixed> $aContext = []) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLevel` | **string**  |  |
| `strMessage` | **string**  |  |
| `aContext` | **array<string,mixed>**  |  |


[[go to top]](#icalendar)

---
### read
Reads the given file using an iCalReader instance.


```php
public iCalendar::read(string $strFilename) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |

**Return Type:** *int*



[[go to top]](#icalendar)

---
### setCalcTimezone
Sets the timezone that is needed for some timeoffset calculations.


```php
public iCalendar::setCalcTimezone(\SKien\iCal\iCalTimezone $oCalcTimezone) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oCalcTimezone` | **\SKien\iCal\iCalTimezone**  |  |


[[go to top]](#icalendar)

---
### setEncoding
Set the encoding for the file.


```php
public iCalendar::setEncoding(string $strEncoding) : void

```
For export:
- always use UTF-8 (default).
  only exception i found so far is MS-Outlook - it comes in trouble with german
  umlauts, so use 'Windows-1252' instead.
  please send note to s.kientzler@online.de if you found any further exceptions...

For import:
-  feel free to use your preferred charset (may depends on configuration of your system)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strEncoding` | **string**  |  |


[[go to top]](#icalendar)

---
### setLogger
Sets a PSR3 logger instance on the object.


```php
public iCalendar::setLogger(\Psr\Log\LoggerInterface $oLogger) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oLogger` | **\Psr\Log\LoggerInterface**  |  |


[[go to top]](#icalendar)

---
### setName
Sets the name of the calendar.


```php
public iCalendar::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |


[[go to top]](#icalendar)

---
### write
Write iCalendar to file.


```php
public iCalendar::write(string $strFilename = '', bool $bTest = false) : string

```
Build html header and echoes the internal buffer.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |
| `bTest` | **bool**  | output to browser for 'fast' testing... |

**Return Type:** *string*



[[go to top]](#icalendar)

---
### writeData
Writes the data for current informations.


```php
public iCalendar::writeData(\SKien\iCal\Writer $oWriter) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oWriter` | **\SKien\iCal\Writer**  |  |


[[go to top]](#icalendar)

---

